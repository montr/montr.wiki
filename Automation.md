## FAQ

* **Why only one automation condition at the top level?**\
  It is enough for only one condition to describe all cases. It would not be clear which operator (and/or) used if multiple conditions specified at the top level.
* **Why each automation condition stored as separate row in db?**\
  For easy db migrations.