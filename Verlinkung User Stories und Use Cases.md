### Namensschema
Wenn ein Use Case oder eine User Story im Tracker angelegt wird und diese jemandem zugewiesen wurde, erstellt diese Person eine neue Branch (vom master aus), welche dem folgenden Namensschema entspricht: 
- Bei Use Case: **usecase-[ISSUE_ID]**
- Bei User Story: **story-[ISSUE_ID]**

### Commits innerhalb dieser Branches
Commits innerhalb brauchen nicht die Issue in der Commit Message referenzieren, da die ganze Branch bereits den Fortschritt dokumentiert. Sobald jedoch der Use Case bzw. die User Story fertig gestellt ist, sollte entweder der letzte Commit, oder der Merge auf die Master-Branch, auf die Issue im Tracker verweisen.