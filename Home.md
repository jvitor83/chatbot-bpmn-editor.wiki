# Using

- Use the following elements:
    * `User Task` for Intent
    * `Service Task` for Utter

- Use the Id property at the above Tasks to get used in intent, utter and story names.
- Use the **Element Documentation** property of the root element (the one without selection) to be the utter fallback.
- Put the utters or intents at the **Element Documentation** like:
```
Yes
---
Sure
```
> PS: Each item should be divided by `---` or `|`.

***

# Sample

File: https://raw.githubusercontent.com/jvitor83/chatbot-bpmn-editor/master/sample-bpmn.xml

[[https://github.com/jvitor83/chatbot-bpmn-editor/blob/master/sample-bot.JPG|alt=bpmn-xml]]

***

# Testing

Test with: https://github.com/lappis-unb/rasa-ptbr-boilerplate

Requirements: [Git](https://git-scm.com/downloads) and [Docker](https://www.docker.com/get-started)

On terminal (or `git bash` in windows):
```shell
git clone https://github.com/lappis-unb/rasa-ptbr-boilerplate.git
cd rasa-ptbr-boilerplate
# change at bot/config.yml the policy MemoizationPolicy to AugmentedMemoizationPolicy
# replace with the generated files (bot/data/intent, bot/data/nlu.md, bot/domain.yml)
make first-run
make run-shell
```