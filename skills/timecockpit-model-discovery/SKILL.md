---
name: timecockpit-model-discovery
description: Explores a time cockpit tenant's customized data model over MCP with get_entities, describe_entity, get_forms, describe_form, get_environment and the local data model resources, and turns the result into technical names that actually exist. Use when a user asks which fields an entity has, how customers, projects, tasks and timesheets are related, what a form shows or why a field on it is read-only, what a tenant administrator customized, or before writing TCQL, a field projection, a list parameter, or any create, update or delete call.
compatibility: Any agent connected to a time cockpit MCP server (remote HTTP host or local stdio host). The timecockpit:// resources and the get_resource fallback exist on the local host only.
metadata:
  version: "1.7"
---

# time cockpit Model Discovery

No two time cockpit tenants share the same data model. Administrators add properties to
shipped entities, define entities of their own, and rename captions. So assume nothing:
**discover, then act**. A guessed technical name is the most common cause of a failed call
and of a confidently wrong answer.

Tool names here are bare. Clients prefix them with the server name, for example
`mcp__timecockpit__describe_entity`.

## 1. Discovery order

1. `get_environment` (or `get_current_user`) — confirms which environment and acting user the
   session is bound to. `get_environment` returns `currentUser` (the acting user's
   `APP_UserDetail` record), `globalSettings` (the tenant's `APP_GlobalSettings` record, or
   `null` when not readable) and `namedSets` (evaluated named sets keyed by name, e.g.
   `APP_CurrentUserRoles`; a tenant may define its own — read the keys rather than assume only
   that one). Each named set is an object, not a bare array:
   `{ "rows": [ … ], "count": N, "truncated": false }`, where `count` is the rows returned and not
   the set's total. Records use the same shape as query rows: relations are reference objects,
   credential-like members are omitted. The envelope also carries its own `truncated` flag and
   `warnings`: an environment too large for the response limit is **shortened rather than
   refused** — named-set rows go first, then `globalSettings`, then members of `currentUser`
   (identity last). So check `truncated` on the envelope and on each set before treating a set as
   the complete picture, and read `warnings` to see what was dropped. When a set you need came back
   `truncated`, call `get_named_set` with that `namedSetName` — it reads that one set under a far
   larger row and response limit (10000 rows by default) and returns the same shape plus `name` and
   `warnings`; it too shortens itself and sets `truncated` rather than failing. It reports identity, not
   permissions; never infer from it what the user may read or write. The server authorizes every
   call independently.
2. `get_entities` — the entity inventory. `nameContains` is a case-insensitive substring;
   `customOnly: true` returns only tenant-defined entities.
3. `describe_entity` — the full shape of one entity. Call it before you write a property name
   anywhere.

Metadata is stable within a session: discover an entity once and reuse the result.

## 2. Naming

| Prefix | Meaning |
| --- | --- |
| `APP_` | shipped with time cockpit — `APP_Timesheet`, `APP_Project`, `APP_Task`, `APP_Customer`, `APP_UserDetail` |
| `USR_` | added or defined by this tenant's administrator |
| `SYS_` | internal entities and members; never exposed by entity discovery, `describe_entity`, TCQL or CRUD. The one carve-out is a *named list* whose own stored name happens to begin with `SYS_`: a list is a signed model artifact and is never screened by its name, so `get_lists` may report one on either host |

- Primary keys follow `<EntityName>Uuid`: `APP_Timesheet` gives `APP_TimesheetUuid`.
  `describe_entity` reports it as `primaryKeyName`, and record rows also carry it as
  `objectUuid`.
- `isCustom: true` marks tenant-specific entities and properties. It is the direct answer to
  "what did our administrator change": `get_entities` with `customOnly: true` for whole
  entities, plus the `isCustom` properties on shipped entities.
- Some model elements carry no prefix at all (action parameter entities in particular). Use the
  name exactly as the tool reported it; never normalize or "fix" it.
- `label` is the caption the model defines for an element. It is the **language-neutral** caption
  on every surface (`get_entities`, `describe_entity`, and likewise `friendlyName` on
  `get_lists`), not a translation into the user's language — a tenant whose desktop is German
  still sees English captions here. Match the user's wording against `label`
  loosely, fall back to `name`, and always send `name` to the server.

## 3. Reading describe_entity

`properties` is one flat list holding stored properties *and* relations:

```jsonc
{
  "name": "APP_Timesheet", "primaryKeyName": "APP_TimesheetUuid",
  "displayPropertyName": "APP_Description",
  "defaultListName": "APP_DefaultTimesheetList",
  "description": "One booked time entry of one user ...",
  "properties": [
    { "name": "APP_BeginTime", "dataType": "DateTime", "isRequired": true,
      "description": "Authoritative start of the booking, always set. ..." },
    { "name": "APP_DurationInHours", "dataType": "Number", "isCalculated": true },
    { "name": "APP_Project", "dataType": "Relation", "isRelation": true, "relatedEntity": "APP_Project" },
    { "name": "USR_Billable", "dataType": "Boolean", "isCustom": true }
  ]
}
```

- `description` — one or two sentences of usage guidance, on the entity and on properties. It says
  what `label` cannot: which of several look-alike members actually applies, and when. Read it
  before you pick between members that differ only by suffix — `APP_Timesheet` alone has four
  `Number` rate members, four billing flags, and an `APP_BeginTime`/`APP_BeginTimeActual` pair whose
  authority depends on `APP_IsDurationTimesheet`. Where a description contradicts your assumption,
  the description wins; where it is absent, fall back to the structural flags below.
  **Absence is normal, not an error and not a signal about the element.** Descriptions exist for
  entities shipped with time cockpit and for the properties agents most often confuse; tenant-defined
  (`USR_`) elements never carry one, because nothing is invented for them, and a shipped element may
  simply not be covered yet. Never tell a user an element is undocumented, deprecated or unimportant
  because it has no `description`, and never paraphrase a missing one into a guess of your own.
- `isRelation` / `relatedEntity` — a navigation to another entity. This is how the model is
  connected; there is no separate relations list.
- `isCalculated` — evaluated from a formula, not stored. Read it, query it, filter on it; never
  put it in `data` on `create_object`/`update_object`. The server
  rejects the write, so sending one costs a round trip and tells the user nothing. `isReadOnly` is
  set for the same members and for any other member the model does not permit writing.
- `dataType` on a calculated member is the type its formula returns, so a calculated hour count
  reads as `Number` and a calculated day as `DateTime`. `Unknown` means the host could not
  determine the type — treat the value as opaque rather than assuming a string.
- `isBlob` — large binary or file content. Excluded from default projections; request it
  explicitly and only when the user actually needs it.
- `isRequired` — must be supplied on create. `isDisplayProperty` backs the record's
  `displayValue`. `isReadOnly` is always true for a calculated member on both hosts; beyond that a
  host may know of further non-writable members, so `false` means "nothing known against it"
  rather than a guarantee.
- `dataType` is a small logical set (`String`, `Number`, `Integer`, `Boolean`, `DateTime`,
  `Date`, `Time`, `Duration`, `Uuid`, `Relation`, `Binary`, `Unknown`), not a storage type.
- `truncated` — true when the response limit shortened the answer; `warnings` says what was dropped.
  A truncated result is **not** the entity's full property list, so do not conclude that a member is
  missing from the model, and say so plainly rather than presenting a partial list as complete.
  Descriptions are dropped before properties are, so a truncated result may name every member while
  describing none.

## 4. Relations and how the domains connect

Read `relatedEntity`; never assume a chain. In a stock model the business core links as
`APP_Timesheet.APP_Project`, `APP_Timesheet.APP_Task`, `APP_Timesheet.APP_UserDetail` and
`APP_Project.APP_Customer`, so a customer name reads as
`APP_Timesheet.APP_Project.APP_Customer.APP_CompanyName`. Confirm each hop with
`describe_entity` before relying on it: a tenant may add its own relation and expect that one to
be used instead. Present relationships as navigation paths, naming the entity each hop lands on.

## 5. Forms and lists are not part of describe_entity

`describe_entity` reports data shape, plus one pointer into the list world: `defaultListName`,
the list the model treats as this entity's default. When it is present, run that list rather than
picking among the candidates — it is reported only if the caller may actually run it. It is absent
when the model names no default, and it can also be absent on the remote host when the tenant's
metadata does not carry it, so treat a missing value as "no default known", never as an error.

Forms and the rest of the lists are separate model artifacts. `get_lists` reports named lists with
the `targetEntity` they read — that is how to find the saved views belonging to an entity (see
`timecockpit-lists-and-actions`), and on the local host a list's detail resource also names the
form it opens for editing. Shipped artifacts follow patterns like `APP_DefaultTimesheetList`
and `APP_TimesheetForm`, but confirm any such name through `get_lists` or `get_forms` before using
it.

### Forms: get_forms and describe_form

A **form** is the view that shows and edits one record. Its definition answers what
`describe_entity` cannot: which members the application actually presents, how they are grouped,
when a field is read-only or hidden, and which lists appear as tabs of related records. Use it when
a user asks "what is on the project form", "why can I not edit this field" or "where do I see the
tasks of a project", and before proposing a change to a form.

- `get_forms { "filter": "project" }` lists forms with `name`, `friendlyName` and `targetEntity`.
  The filter is a case-insensitive substring on the technical and the friendly name, applied before
  the row limit; `truncated: true` means more forms matched than fit, so narrow the filter. The
  filter does not look at `targetEntity`: a form such as `USR_QuickEdit` for `APP_Project` does not
  match `project`. To find all forms of an entity, call `get_forms` without a filter and select by
  `targetEntity`; a name filter is only a shortcut and never proves that an entity has no other form.
- `describe_form { "formName": "APP_ProjectForm" }` returns the definition as `tabs` → `sections`
  → `fields`. Nothing is executed and no record is loaded, on either host.
- A form that declares queries lists them under `queries`: `name`, the TCQL source in `query` and
  its `parameters` (`name`, `value` expression). A field bound to `=Query.<Name>.<Column>` shows a
  result column of that query.

Reading the result:

- A field's `kind` is the cell type of the definition (`BoundCell`, `TextCell`, `RelationCell`,
  `BackReferenceCell`, ...). `content` is its binding expression: `=Current.APP_Code` shows the
  member `APP_Code` of the record, a longer path such as `=Current.APP_Project.APP_Customer` follows
  relations. Look the member up with `describe_entity` on `targetEntity` for its type.
- `attributes` holds every other setting the author wrote, under the definition's own names — for
  example `IsReadOnly`, `IsVisible`, `IsEnabled` and `DefaultValue` expressions, or the `List` a
  relation cell picks from. A value that starts with `=` is an expression in the time cockpit
  expression language; it is returned as written, not evaluated, so say "read-only when …" rather
  than claiming the current state of a record.
- A tab of `kind` `BackReferenceTab` shows the records that reference this one: `backReference`
  names the relation and `list` the named list that renders them. Pass that list name to
  `describe_list` or `execute_list` (see `timecockpit-lists-and-actions`).
- `header` values are usually expressions too (`=:FriendlyName('APP_Project')`,
  `=:Translate('…')`); they resolve to a caption in the user's language only inside the application.
- Layout columns are not reported: a section lists its fields in definition order.
- `truncated: true` means the definition did not fit the response limit; `warnings` says what was
  left out, in this order: the `attributes`, fields at the end, the `queries`, and finally all
  `tabs`. Do not present a truncated form as complete, and do not read an empty `tabs` or a missing
  `queries` next to such a warning as "the form has none". A warning that elements referencing system members were left out is by design.

A form on an entity that is hidden from MCP is neither listed nor describable, and
`describe_form` answers an unknown name, a hidden form and the name of a list with the same
"not found" message. Do not retry with spelling variants; use `get_forms`.

## 6. Local host only: model resources

- `timecockpit://datamodel` — compact index of every visible entity with property, relation and
  trigger and validation rule counts (enabled and disabled each), plus visible list and action names. The fastest
  whole-model overview.
- `timecockpit://datamodel/forms/{formName}` — the same form definition `describe_form` returns.
  The index does not list forms; find their names with `get_forms`.
- `timecockpit://datamodel/lists/{listName}` and `.../actions/{actionName}` — full definitions,
  including query or script source. Action definitions are read-only model metadata here: model
  actions cannot be run over MCP on either host; the user runs them in the time cockpit UI.
- `timecockpit://datamodel/entities/{entityName}/triggers/{triggerName}` — one trigger, enabled or
  not; `disabled: true` means it does not run. Use it to check whether a trigger is active.
- `timecockpit://currentUser`, `timecockpit://globalSettings` — the same records as
  `get_environment`'s `currentUser`/`globalSettings`: relation members are `{objectUuid,
  displayValue}` objects (not reduced to bare UUIDs), and credential-like members are omitted.

The index omits property names and source text by design; expand through `describe_entity` or
the detail resources. Clients that cannot read MCP resources natively pass the same URI to
`get_resource`. The remote host has no model resources — use the discovery tools there.

## 7. Recipes

**"Which fields does a timesheet have?"**

```
get_entities    { "nameContains": "timesheet" }
describe_entity { "entityName": "APP_Timesheet" }
```

Answer grouped — identity, time, assignment (relations), billing — and call out the tenant
additions (`isCustom`) separately, since those are what the admin added.

**"How are our customers, projects, tasks and timesheets related?"** Run `describe_entity` on
`APP_Timesheet`, then on each `relatedEntity` it names, and report the resulting navigation
paths. Flag any `isCustom` relation as a tenant-specific link.

**"What did our administrator customize?"** `get_entities { "customOnly": true }` for
tenant-defined entities, then `describe_entity` on each business entity and list the properties
where `isCustom` is true.

**"We don't seem to have an entity for X" (attendance, cost centre, tickets, ...):** absence from
the shipped `APP_` set is not absence from the model. Run `get_entities { "nameContains": "<keyword>" }`
and `get_entities { "customOnly": true }`, and check `get_lists { "filter": "<keyword>" }` for a
matching saved view, before telling the user the tenant does not track the concept.

## 8. Feeding discovery into the rest of the surface

Discovered names go straight into `timecockpit-tcql` (queries and filters),
`timecockpit-time-tracking` (typed timesheet reads and writes, `fields` and `additionalFields`),
`timecockpit-record-management` (generic create, update, delete),
`timecockpit-lists-and-actions` (saved views) and `timecockpit-reporting`
(turning results into figures). For connecting a client, access modes and scopes, see
`timecockpit-mcp-setup`.

## 9. When metadata is unavailable

- `describe_entity` on an unknown, internal or hidden entity returns a not-found error pointing
  back at `get_entities`. Do not retry with spelling variants and do not guess a technical
  name — hidden entities (`SYS_*` plus a fixed set of shipped telemetry and notification
  entities) are absent from every entity surface by design. Tell the user that data is not exposed
  over MCP. (That screen is on *entities*. A named list is a signed artifact and is never hidden
  for its name or its declared target, so `get_lists` may list one called `SYS_…` — identically on
  both hosts.)
- `get_entities` may report `truncated: true` when the response bound was reached; narrow with
  `nameContains` instead of assuming the model is that small.
- Optional tools (`get_lists`, `describe_list`, `execute_list`, `get_forms`, `describe_form`) may be
  absent for a deployment, tenant or session. Absence is a configuration fact, not an error.
- Never invent a property to make an answer fit. Report what the model does contain, and offer
  the closest discovered alternative.
- For what a shipped `APP_` entity, property or list is meant to do, look it up in the product
  documentation (`timecockpit-documentation-lookup`). The documentation describes the shipped
  model; the live metadata remains the authority for what this tenant has.
