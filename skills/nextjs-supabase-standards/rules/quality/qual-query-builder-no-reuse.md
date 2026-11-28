---
title: "Build a fresh Supabase query for every request; never reuse a builder"
description: "Supabase filter methods like .eq(), .in() and .order() change the builder they are called on and return that same builder. Reusing one builder for two queries carries the first query's filters into the second."
impact: MEDIUM
impact_description: "A reused builder returns wrong results that look plausible: a list missing rows, or a count that is too low, with no error."
tags: [quality, supabase, typescript]
detection_grep: ".eq("
sources: ["https://supabase.com/docs/reference/javascript/using-filters", "https://github.com/supabase/supabase-js/tree/master/packages/core/postgrest-js"]
---

## Build a fresh Supabase query for every request; never reuse a builder

**Impact: MEDIUM (A reused builder returns wrong results that look plausible: a list missing rows, or a count that is too low, with no error.)**

## Why This Matters

`supabase.from(table).select()` returns a new builder each time. Filter methods (`.eq()`, `.in()`, `.order()`, `.range()` and the rest) add to that builder's request and return the same object. So calling a filter without reassigning still applies it, and conditional chains work either way.

The trap is the other direction. If you keep one builder in a variable and use it for two queries, the second query gets every filter the first one added, because they share one request.

## Good

```typescript
// One builder per query. A helper returns a new builder each call.
const scansFor = (orgId: string) =>
  supabase.from("scans").select("*").eq("org_id", orgId)

const { data: active } = await scansFor(orgId).eq("status", "active")
const { data: failed } = await scansFor(orgId).eq("status", "failed")

// Conditional filters on a single query are fine.
let query = supabase.from("scans").select("*").eq("org_id", orgId)
if (status) query = query.eq("status", status)
const { data } = await query
```

## Bad

```typescript
const base = supabase.from("scans").select("*").eq("org_id", orgId)

const { data: active } = await base.eq("status", "active")
// `base` now also filters on status=active, so this asks for
// status=active AND status=failed and returns nothing.
const { data: failed } = await base.eq("status", "failed")
```

## Note

An earlier version of this rule said the builder was immutable and that `query.eq(...)` without reassignment does nothing. That is wrong: in postgrest-js, `eq()` appends the filter and returns `this`. Reassigning is still a fine habit, but its absence is not a bug.
