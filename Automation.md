## FAQ

* **Q:** Why only one condition at the top level?\
  **A:** It is enough for only one condition to describe all cases. It would be not clear what operator (and/or) used if multiple conditions specified at the top level.
*  **Q:** Why each condition stored as separate row in db?\
   **A:** For easy db migrations.