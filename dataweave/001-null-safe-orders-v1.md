# [ID] Null Safe promt
**Category:**  DataWeave 

**Status:**  Retired or Superseded by v2

**Model/tool used:**  Playground, Dataweave 2.0

**Date:** 2026-12-12

**Version:**  v1

## Goal
Prompt for null-safe check in Data Weave expression

## Prompt (R-T-C-F-C)
**Role:**

Act as a Senior MuleSoft Developer with expertise in DataWeave 2.0, API development, data transformation, and production-grade error handling.

**Task:**

Develop a null-safe DataWeave 2.0 script that transforms the given input JSON into the required output JSON without throwing null pointer, missing field.

**Context:**

The script must handle:
Null input payloads.
Missing JSON fields.
Empty strings and empty arrays.

**Format:**

Provide:
1. Complete DataWeave 2.0 code.
2. Input JSON example.
3. Expected output JSON.
4. Explanation of each transformation.
5. Null-handling techniques used.
6. Positive and negative test cases.
   
**Constraints:**

DataWeave 2.0 syntax only. Handle nulls safely. No hardcoded values. If something is ambiguous, ask before assuming.

## Sample input (sanitized)

```
[
  { "id": "O-1001", "status": "SHIPPED", "date": "2026-12-01T10:30:00Z", "customer": { "email": "a@example.com" },
    "items": [ { "sku": "A1", "qty": 2, "price": 10.00 }, { "sku": "B2", "qty": 1, "price": 25.50 } ] },
  { "id": "O-1002", "status": "PENDING", "date": "2026-12-03T08:15:00Z", "customer": { "email": null },
    "items": [ { "sku": "C3", "qty": 4, "price": 5.00 } ] },
  { "id": "O-1003", "status": "SHIPPED", "date": "2026-12-05T17:45:00Z", "customer": { "email": "c@example.com" },
    "items": [ { "sku": "A1", "qty": 1, "price": 10.00 } ] },
  { "id": "O-2001", "status": "PENDING", "date": "2026-12-07T09:00:00Z", "customer": { "email": "" }, "items": null },
  { "id": "O-2002", "status": "CANCELLED", "customer": { "email": "d@example.com" }, "items": [] },
  { "id": "O-4001", "status": "NEW", "date": "2026-12-05T17:45:00Z",
    "items": [ { "sku": "A1", "qty": null, "price": 10 }, { "sku": "B2", "qty": 3 } ] }
]
```
## Script received
```
%dw 2.0
import try, orElse from dw::Runtime
output application/json skipNullOn="everywhere"

// ---- TEST-ONLY CONFIG (Playground). In Mule, replace with p("...") or vars.* ----
var dateFmt       = "yyyy-MM-dd"
var defaultStatus = "UNKNOWN"
// -----------------------------------------------------------------------------------

// Blank/whitespace strings -> null; other values pass through
fun clean(v) = v match {
  case s is String -> if (isBlank(s)) null else trim(s)
  else -> v
}

// Safe numeric cast: null, "", "abc" -> 0 instead of an error
fun toNum(v) = if (clean(v) == null) 0 else (try(() -> v as Number) orElse 0)

// Safe date formatting: null, blank, or invalid -> null (key omitted)
fun toDate(v) =
  if (clean(v) == null) null
  else (try(() -> (v as DateTime) as String {format: dateFmt}) orElse null)

// Null/non-array items -> []; non-object entries dropped
fun lines(items) =
  (if (items is Array) items else [])
    filter ($ is Object)
    map (item) -> do {
      var qty   = toNum(item.qty)
      var price = toNum(item.price)
      ---
      {
        sku:       clean(item.sku),
        quantity:  qty,
        unitPrice: price,
        lineTotal: qty * price
      }
    }

// Normalise the payload to an array of objects
var orders = payload match {
  case is Array  -> payload
  case is Object -> [payload]
  else           -> []
}
---
orders filter ($ is Object) map (o) -> do {
  var items = lines(o.items)
  ---
  {
    orderId:       clean(o.id),
    status:        clean(o.status) default defaultStatus,
    orderDate:     toDate(o.date),
    customerEmail: clean(o.customer.email),
    itemCount:     sizeOf(items),
    totalAmount:   sum(items map ($.lineTotal)),
    items:         items
  }
}
```

## Output received
```[
  {
    "orderId": "O-1001",
    "status": "SHIPPED",
    "orderDate": "2026-12-01",
    "customerEmail": "a@example.com",
    "itemCount": 2,
    "totalAmount": 45.5,
    "items": [
      {
        "sku": "A1",
        "quantity": 2,
        "unitPrice": 10,
        "lineTotal": 20
      },
      {
        "sku": "B2",
        "quantity": 1,
        "unitPrice": 25.5,
        "lineTotal": 25.5
      }
    ]
  },
  {
    "orderId": "O-1002",
    "status": "PENDING",
    "orderDate": "2026-12-03",
    "itemCount": 1,
    "totalAmount": 20,
    "items": [
      {
        "sku": "C3",
        "quantity": 4,
        "unitPrice": 5,
        "lineTotal": 20
      }
    ]
  },
  {
    "orderId": "O-1003",
    "status": "SHIPPED",
    "orderDate": "2026-12-05",
    "customerEmail": "c@example.com",
    "itemCount": 1,
    "totalAmount": 10,
    "items": [
      {
        "sku": "A1",
        "quantity": 1,
        "unitPrice": 10,
        "lineTotal": 10
      }
    ]
  },
  {
    "orderId": "O-2001",
    "status": "PENDING",
    "orderDate": "2026-12-07",
    "itemCount": 0,
    "totalAmount": 0,
    "items": [
      
    ]
  },
  {
    "orderId": "O-2002",
    "status": "CANCELLED",
    "customerEmail": "d@example.com",
    "itemCount": 0,
    "totalAmount": 0,
    "items": [
      
    ]
  },
  {
    "orderId": "O-4001",
    "status": "NEW",
    "orderDate": "2026-12-05",
    "itemCount": 2,
    "totalAmount": 0,
    "items": [
      {
        "sku": "A1",
        "quantity": 0,
        "unitPrice": 10,
        "lineTotal": 0
      },
      {
        "sku": "B2",
        "quantity": 3,
        "unitPrice": 0,
        "lineTotal": 0
      }
    ]
  }
]
```

## Validation
How I checked it: Playground
Result: Partial
Bugs found in AI output: NA

## What I learned
- With the prompt i wrote the output generated with including all fields from payload and it ommitted the null or empty values which are missing.
**The 4 biggest problems**
1. No actual data. The AI will invent an input and output, and your script will be built on its guess. The sample orders JSON must be pasted in, which is the number one rule of DataWeave prompts.
2. "Handle nulls safely" has no policy. For each field, which should it do: default, omit, or fail? You asked in my last review whether total: 0 is right for an order with no items. That decision belongs in your prompt.
3. "No hardcoded values" conflicts with defaults. A fallback like "unknown@example.com" is a hardcoded value. Say "defaults come from a variable at the top of the script" or allow specific defaults.
4. Missing technical constraints. Mule version, output type, and the chaining rule you learned (wrap each lambda in parentheses) are all absent. Without that rule, the AI repeats the map on Boolean error I gave you.

## Next version change
- 002-null-safe-orders-v2.md
