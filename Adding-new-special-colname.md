If you want to add a new column to the `log.csv` and use it in a Case Study, follow these steps:

- Go to `apps/analyzer/models.py`
- Look for the `default_special_colnames` function and add a new key and value.
    ```
    {
      "Case": "ocel:eid",
      "Activity": "ocel:activity",
      "Screenshot": "ocel:screenshot:name", 
      "Variant": "ocel:variant",
      "Timestamp": "ocel:timestamp",
      "NameApp": "FileName",
      "EventType": "ocel:type:event",
      "CoorX": "ocel:click:coorX",
      "CoorY": "ocel:click:coorY",
      "Header": "header"
    }
    ```
- Create a new Case Study from the UI and you should see a new input appear on the "Configuration" section.

---

Adding new values will not affect previous case study, which will keep only those values with which they were created