# `check` tag

```
---
exists:
  cause: null
  data: {}
  dependency: null
  description: mario.py exists.
  log:
  - checking that mario.py exists...
  name: exists
  passed: true
compiles:
  cause: null
  data: {}
  dependency: exists
  description: no syntax errors in mario.py.
  log:
  - running python -m py_compile mario.py...
  - checking that program exited with status 0...
  name: compiles
  passed: true
prints_four_question_marks:
  cause:
    actual: ''
    expected: ????
    help: null
    rationale: expected "????", not ""
  data: {}
  dependency: compiles
  description: prints four question marks
  log:
  - running python mario.py...
  - checking for output "????"...
  name: prints_four_question_marks
  passed: false
---

{% assign exists = page.exists %}
{% assign compiles = page.compiles %}
{% assign prints_four_question_marks = page.prints_four_question_marks %}

{% assign site = {} %}
{% assign page = {} %}
{% assign layout = {} %}
```