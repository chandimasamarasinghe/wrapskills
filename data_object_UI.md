[
  {
    "name": "Data Object name",
    "input_type": "required",
    "description": "Name of the reusable Data Object in PascalCase.",
    "placeholder": "[DataObjectName]"
  },
  {
    "name": "Data Object label",
    "input_type": "required",
    "description": "Display label for the Data Object.",
    "placeholder": "[Human-readable label, e.g. \"Flight Segment\"]"
  },
  {
    "name": "Data Object description",
    "input_type": "required",
    "description": "Brief description of the represented data.",
    "placeholder": "[Brief description of what this data object represents]"
  },
  {
    "name": "Apply-to class",
    "input_type": "required",
    "description": "Parent/apply-to class; the Data Object class is derived by appending the Data Object name.",
    "placeholder": "[Apply-to class]"
  },
  {
    "name": "Property name",
    "input_type": "required",
    "description": "Repeat for each property.",
    "placeholder": "[PropertyName]"
  },
  {
    "name": "Property type",
    "input_type": "required",
    "description": "Pega type for each property; repeat for each property.",
    "placeholder": "[Text | Integer | Decimal | Date | DateTime | TrueFalse | Page | Page List]"
  },
  {
    "name": "Property label",
    "input_type": "required",
    "description": "Display label for each property; repeat for each property.",
    "placeholder": "[Display label]"
  },
  {
    "name": "Property required status",
    "input_type": "required",
    "description": "Whether each property is required; repeat for each property.",
    "placeholder": "[Yes | No]"
  },
  {
    "name": "Data source type",
    "input_type": "required",
    "description": "Source type for the planned data pages.",
    "placeholder": "[Report Definition | Activity | REST Connector | Data Transform]"
  }
]