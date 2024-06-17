## Moddify configuration

To add a new feature extraction we must firts declare the name that will be presented to the user when selecting the technique and the name of the function that will implement the function.

Depending on the type of extractor we will want to add this information in either `configuration/single_feature_extractors.json` or `configuration/aggregate_feature_extractors.json` in the form of a key-value pair as follows:

```json
{
    "ui_elem_location-class": "centroid_ui_element_class",
    "ui_elem_location-class_plaintext": "centroid_ui_element_class_or_plaintext",
    "class-ui_elem_location": "class_centroid_ui_element",
    "class_plaintext-ui_elem_location": "class_or_plaintext_centroid_ui_element",
    "xpath-class": "xpath_class",
    "xpath+ui_elem_class-existence": "xpath_ui_elem_class_existence",
    "ui_compo-existence": "ui_compo_existence",
    "xpath-class_filtered_by_attention": "xpath_class_filtered_by_attention",
    "ui_compos_stats": "ui_compos_stats"
    "<NEW_FEATURE_EXTRACTION_NAME>": "<NEW_FEATURE_EXTRACTION_TECHNIQUE>"
}
```

## Implementation

Next we will want to implement the function with name `<NEW_FEATURE_EXTRACTION_TECHNIQUE>` in either `apps/featureextraction/UIFEs/single_feature_extraction_techniques.py` or `apps/featureextraction/UIFEs/aggregate_features_as_dataset_columns.py`