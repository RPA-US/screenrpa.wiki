To add a new phase to the pipeline in the RIM framework, follow these steps:

*     Open the "core/settings.py" file and locate the "default_phases" list (on line 237).
*     Add the new phase as a possible option in the list.


`default_phases = [`
    `'ui_element_detection',`
    `'ui_elements_classification',`
    `'gaze_analysis',`
    `'process_discovery',`
    `'feature_extraction_technique',`
    `'extract_training_dataset',`
    `'decision_tree_training',`
    `# Add your new phase here`
`]`

*     Open the "apps/analyzer/views.py" file and locate the "to_exec_args" dictionary on line 52.
*     Add a new key-value pair to the dictionary for the new phase.
*     The value should be a function associated with the new phase and its arguments.

`to_exec_args = {`
    `'ui_elements_detection': (...)`
            `if case_study.ui_elements_detection else None,`
    `'gaze_analysis': (...)`
            `if case_study.gaze_analysis else None,`
    `'ui_elements_classification': (...)`
            `if case_study.ui_elements_classification else None,`
    `'process_discovery': (...)`
            `if case_study.process_discovery else None,`
    `'extract_training_dataset': (...)```
            `if case_study.extract_training_dataset else None,`
    `'feature_extraction_technique': (...)`
            `if case_study.feature_extraction_technique else None,`
    `'decision_tree_training': (...)`
            `if case_study.decision_tree_training  else None`
    `# Add your new phase and associated function here`
`}`

*     Open the "apps/analyzer/views.py" file and locate the "execute" function on line 190.
*     Add a check to ensure that there is at least one phase to execute.

if case_study.ui_elements_detection or case_study.ui_elements_classification or case_study.feature_extraction_technique or case_study.gaze_analysis or case_study.extract_training_dataset or case_study.decision_tree_training or case_study.process_discovery # or ... Add your phase:
