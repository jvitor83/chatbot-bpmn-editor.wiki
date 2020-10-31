Use the following elements:
* `User Task` for Intent
* `Service Task` for Utter

Put the utters with NEW LINE plus `- ` at the **Element Documentation**

Sample:
```
- Yes
- Sure
```

Note: Start and Exclusive Gateway should have a Sequence Flow with text (name - will be used to generate the intent).

***

Sample:

File: https://raw.githubusercontent.com/jvitor83/chatbot-bpmn-editor/master/sample-bpmn.xml

[[https://github.com/jvitor83/chatbot-bpmn-editor/blob/master/sample-bot.JPG|alt=bpmn-xml]]

***

Test with: https://github.com/lappis-unb/rasa-ptbr-boilerplate

Like:
```shell
git clone https://github.com/lappis-unb/rasa-ptbr-boilerplate.git
cd rasa-ptbr-boilerplate
# replace with the generated files (bot/data/intent, bot/data/nlu.md, bot/domain.yml)
make first-run
make run-shell
```