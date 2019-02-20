Widget to display the number of unread emails in gmail.

![none](https://raw.githubusercontent.com/wiki/burik666/yagostatus/examples/gmail/none.png)
![unread](https://raw.githubusercontent.com/wiki/burik666/yagostatus/examples/gmail/unread.png)

Follow the instructions by Google: https://developers.google.com/gmail/api/quickstart/python

Instead of `quickstart.py` take [check.py](examples/gmail/check.py).

```yml
widgets:
  - widget: exec
    command: "cd /path/to/checkscript && ./check.py"
    interval: 60
    events:
        - button: 1
          command: xdg-open "https://mail.google.com/mail/"
        - button: 3 # refresh
          command: "cd /path/to/checkscript && ./check.py"
          output: true

```
