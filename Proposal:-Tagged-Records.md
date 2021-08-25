**Work in Progress**

Outline: Pop-11 would benefit from the introduction of a dictionary-like record type with tagged fields that has syntax like:
```
tagged{ foo = 1, bar = false, gort = f() }
```
Tagged-records would act like ordinary records in many ways but would share a single key. They would contain a pointer to the sorted tag-set.