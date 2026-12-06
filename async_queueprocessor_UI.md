[
  {
    "name": "Queue Processor name / purpose (`pyPurpose`)",
    "input_type": "required",
    "description": "Queue Processor name / purpose (`pyPurpose`)",
    "placeholder": "[QUEUE_PROCESSOR_NAME]"
  },
  {
    "name": "Label and description",
    "input_type": "required",
    "description": "Label and description",
    "placeholder": "[LABEL_AND_DESCRIPTION]"
  },
  {
    "name": "Processing Activity name and applies-to class",
    "input_type": "required",
    "description": "Processing Activity name and applies-to class",
    "placeholder": "[PROCESSING_ACTIVITY_NAME_AND_CLASS]"
  },
  {
    "name": "Processing mode (`Immediate` or `Delayed`)",
    "input_type": "required",
    "description": "Processing mode (`Immediate` or `Delayed`)",
    "placeholder": "[PROCESSING_MODE]"
  },
  {
    "name": "Event or business condition that queues each item",
    "input_type": "required",
    "description": "Event or business condition that queues each item",
    "placeholder": "[QUEUE_TRIGGER]"
  },
  {
    "name": "Data/item passed to processing",
    "input_type": "required",
    "description": "Data/item passed to processing",
    "placeholder": "[ITEM_DATA_AND_PARAMETERS]"
  },
  {
    "name": "Retry and failure handling requirements",
    "input_type": "required",
    "description": "Retry and failure handling requirements",
    "placeholder": "[RETRY_AND_FAILURE_POLICY]"
  },
  {
    "name": "Enqueue/dispatch Activity name and applies-to class, if applicable",
    "input_type": "optional",
    "description": "Enqueue/dispatch Activity name and applies-to class, if applicable",
    "placeholder": "[ENQUEUE_ACTIVITY_NAME_AND_CLASS_OR_NONE]"
  },
  {
    "name": "Delay property or delay policy, required for delayed mode",
    "input_type": "optional",
    "description": "Delay property or delay policy, required for delayed mode",
    "placeholder": "[DELAY_CONFIGURATION_OR_NOT_APPLICABLE]"
  },
  {
    "name": "Automatically optimize concurrency (`true` by default)",
    "input_type": "optional",
    "description": "Automatically optimize concurrency (`true` by default)",
    "placeholder": "[AUTO_TUNE_OR_DEFAULT]"
  },
  {
    "name": "Fixed thread count per node, only if auto-tune is disabled",
    "input_type": "optional",
    "description": "Fixed thread count per node, only if auto-tune is disabled",
    "placeholder": "[THREAD_COUNT_OR_NOT_APPLICABLE]"
  },
  {
    "name": "Use manual alert thresholds? If yes, supply both warning and interrupt thresholds",
    "input_type": "optional",
    "description": "Use manual alert thresholds? If yes, supply both warning and interrupt thresholds",
    "placeholder": "[MANUAL_THRESHOLDS_OR_NO]"
  },
  {
    "name": "For a scheduled sweep, explain how items are identified and expected volume",
    "input_type": "optional",
    "description": "For a scheduled sweep, explain how items are identified and expected volume",
    "placeholder": "[SWEEP_DETAILS_OR_NOT_APPLICABLE]"
  }
]