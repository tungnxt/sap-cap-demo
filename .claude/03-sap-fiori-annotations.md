# SAP CAP — Fiori Elements Annotations (CDS)

## Purpose
Control the Fiori Elements UI entirely through CDS annotations — no custom UI code needed.
These annotations live in `app/<appname>/annotations.cds` and are consumed by Fiori Elements templates at runtime.

## File location
`app/<appname>/annotations.cds`

---

## File Header
```cds
using ProcessorService as service from '../../srv/processor-service';
using from '../../db/schema';
```

---

## Draft (required for edit/create in Fiori)
```cds
annotate service.Incidents with @odata.draft.enabled;
```
Enables the full draft choreography: New → Edit → Save/Cancel. Required for any entity the user edits in Object Page.

---

## List Report — what columns appear in the table

```cds
annotate service.Incidents with @(
  UI.LineItem: [
    { $Type: 'UI.DataField', Value: title,          Label: '{i18n>Title}'    },
    { $Type: 'UI.DataField', Value: customer.name,  Label: '{i18n>Customer}' },
    {
      $Type       : 'UI.DataField',
      Value       : status.descr,
      Criticality : status.criticality,  // integer field → Fiori semantic color
      Label       : '{i18n>Status}'
    },
    { $Type: 'UI.DataField', Value: urgency.descr,  Label: '{i18n>Urgency}'  },
  ]
);
```

---

## List Report — filter bar fields
```cds
annotate service.Incidents with @(
  UI.SelectionFields: [ urgency_code, status_code ]
);
```

---

## Object Page — header
```cds
annotate service.Incidents with @(
  UI.HeaderInfo: {
    Title:       { $Type: 'UI.DataField', Value: title       },
    Description: { $Type: 'UI.DataField', Value: customer.name },
    TypeName:        '',
    TypeNamePlural:  '',
    TypeImageUrl: 'sap-icon://alert',
  }
);
```

---

## Object Page — sections (Facets + FieldGroups)
```cds
annotate service.Incidents with @(
  UI.Facets: [
    {
      $Type : 'UI.CollectionFacet',
      Label : '{i18n>Overview}',
      ID    : 'Overview',
      Facets: [
        { $Type: 'UI.ReferenceFacet', ID: 'GeneralInfo', Label: 'General Information', Target: '@UI.FieldGroup#General' },
        { $Type: 'UI.ReferenceFacet', ID: 'Details',     Label: '{i18n>Details}',      Target: '@UI.FieldGroup#Details' },
      ],
    },
    // Sub-table section — renders conversation as editable table inside Object Page
    { $Type: 'UI.ReferenceFacet', Label: '{i18n>Conversation}', ID: 'Conversation', Target: 'conversation/@UI.LineItem#Conversation' },
  ]
);

annotate service.Incidents with @(
  UI.FieldGroup #General: {
    Data: [
      { $Type: 'UI.DataField', Value: title,       Label: '{i18n>Title}'    },
      { $Type: 'UI.DataField', Value: customer_ID, Label: '{i18n>Customer}' },
    ]
  },
  UI.FieldGroup #Details: {
    Data: [
      { $Type: 'UI.DataField', Value: status_code,  Criticality: status.criticality },
      { $Type: 'UI.DataField', Value: urgency_code  },
    ]
  }
);
```

---

## Sub-table LineItem (for Composition children)
```cds
// Target in Facets: 'conversation/@UI.LineItem#Conversation'
annotate service.Incidents.conversation with @(
  title: '{i18n>Conversation}',
  UI.LineItem #Conversation: [
    { $Type: 'UI.DataField', Value: author,    Label: '{i18n>Author}'           },
    { $Type: 'UI.DataField', Value: timestamp, Label: '{i18n>ConversationDate}' },
    { $Type: 'UI.DataField', Value: message,   Label: '{i18n>Message}'          },
  ]
);
```

---

## Value Help — popup dialog for FK fields

### Fixed list (dropdown, no search dialog)
```cds
annotate service.Incidents with {
  status  @Common.ValueListWithFixedValues: true;
  urgency @Common.ValueListWithFixedValues: true;
};
```

### Dynamic value help (search dialog with columns)
```cds
annotate service.Incidents with {
  customer @(
    Common.ValueList: {
      CollectionPath: 'Customers',
      Parameters: [
        { $Type: 'Common.ValueListParameterInOut',      LocalDataProperty: customer_ID, ValueListProperty: 'ID'    },
        { $Type: 'Common.ValueListParameterDisplayOnly',                                ValueListProperty: 'name'  },
        { $Type: 'Common.ValueListParameterDisplayOnly',                                ValueListProperty: 'email' },
      ],
    },
    Common.ValueListWithFixedValues: false
  )
};
```
- `InOut` → maps selected value back to the local FK field
- `DisplayOnly` → shown in the dialog columns for context, not mapped back

---

## Text Display (show label instead of code)
```cds
// Show description text instead of code key
annotate service.Incidents with {
  status  @Common.Text: status.descr;
  urgency @Common.Text: urgency.descr;
};

// For CodeList fields — map code to its description
annotate service.Status  with { code @Common.Text: descr };
annotate service.Urgency with { code @Common.Text: descr };

// For Association — show only the text, hide the ID
annotate service.Incidents with {
  customer @Common.Text: {
    $value              : customer.name,
    ![@UI.TextArrangement]: #TextOnly,  // hides ID, shows name only
  }
};
```

---

## Criticality — Fiori semantic coloring

`criticality` is an Integer field on the CodeList entity. Fiori maps it as:
| Value | Color | Meaning |
|---|---|---|
| 0 | Neutral (grey) | Default |
| 1 | Negative (red) | Error / critical |
| 2 | Critical (orange/yellow) | Warning |
| 3 | Positive (green) | OK / success |

Use in `UI.DataField` or `UI.LineItem`:
```cds
{ $Type: 'UI.DataField', Value: status.descr, Criticality: status.criticality }
```

---

## Entity Title Annotations
```cds
annotate service.Customers with @title: '{i18n>Customer}';
annotate service.Incidents with @title: '{i18n>Incident}';
```

---

## app/services.cds — index file (required)
```cds
// app/services.cds — aggregates all app-level annotation files
using from './incidents/annotations';
```

---

## Common Label Shortcuts
```cds
annotate service.Incidents with {
  status  @Common.Label: '{i18n>Status}';
  urgency @Common.Label: '{i18n>Urgency}';
};
```

---

## Rules
- `@odata.draft.enabled` must be on the service projection, not the DB entity
- `Criticality` field must be an `Integer` (0/1/2/3) — not a string enum
- `UI.Facets` → `CollectionFacet` groups multiple `ReferenceFacet`; `ReferenceFacet` alone is a flat section
- Sub-table target syntax: `'<compositionField>/@UI.LineItem#<qualifier>'`
- `Common.ValueListWithFixedValues: true` = dropdown (no dialog); `false` = search dialog
- `InOut` parameter in ValueList = the FK field that gets populated; always required
- `TextArrangement: #TextOnly` hides the ID — use when ID is meaningless to users (UUID, codes)
- i18n keys format: `'{i18n>KeyName}'` — define in `webapp/i18n/i18n.properties`
