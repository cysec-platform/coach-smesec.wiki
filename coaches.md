# Coaches

A coach is a questionnaire and consists of a set of questions. The questions are asked dynamically, dependend on the previous answers. For each question recommendations can be displayed or achievements can be unlocked.

Each coach is written as a *.xml file. The xsd can be found [here](https://gitlab.fhnw.ch/SMESEC/questionnaire-platform/-/blob/master/cysec_bridge/src/main/resources/questionnaire.xsd) and the sytax is shown below:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<questionnaire id="coach_id" version="1" readableName="name" readableClass="class" order="0" >
  <description>Coach description</description>
  <questions>
    ...
  </questions>
  <library id="library full name">...</library>
</questionnaire>
```
* `questionnaire`: Coach object
* `questionnaire[id]`: Coach identifier as string
* `questionnaire[version]`: Coach version as integer
* `questionnaire[readableName]`: Coach name as string. This name will be displayed on the dashboard.
* `questionnaire[readableClass]`: Coach class name as string. This class name will be displayed on the dashboard.
* `questionnaire[order]`: Coach sort order as integer. The coaches displayed in ascending sort order.
* `questionnaire.description`: Coach description text as string
* `questionnaire.questions`: Coach question collection. For more informations about questions, have a look [here](#Questions)
* `questionnaire.library`: Coach java library as base64 encoded \*.jar file. Further informations about the coach library can be found [here](#logic-and-library)

# Questions

The questions are the main objects of a coach. They contain the question itself and all related logic code. Each question has following syntax:

```xml
<question id="question_id" type="question_type" hidden="false">
  <text>Question text</text>
  <attachments/>
  <listeners/>
  <options>
    ...
  </options>
  <instruction>
    ...
  </instruction>
</question>
```

* `question`: Question object.
* `question[id]`: Question identifier as string.
* `question[type]`: Question type as string.
* `question[hidden]`: Question hidden flag as boolean.
* `question.text`: Question text as string.
* `question.options`: Options of a quesstion. Check out [options](#options) for more informations. Keep in mind, that the options depends on the [type](#question-types) of a question.
* `question.instructions`: Instruction page for a question, have a look [here](#instructions)
for more informations.

## Question Types

Different question types are supported:

* `text`: Only question text is displayed, the options are not needed and will not be shown.
* `yesno`: The question text is displayed togheter with two options. The first option is always yes and the second option is always no. The option text is not needed and will be overwritten. Only one option can be selected.
* `A`: The question text is displayed togheter with multiple options. Only one option can be selected.
* `Astar`: Same as `A` question type, but multiple options can be selected.
* `Astarexcl`: Same as `Astar` question type, but if the None option is selected, then the other question are deselected automatically.

# Options

Options are possible answers for a question. Except for question type `text` all other question types support options. Each option has following syntax:

```xml
<option id="option_id">
  <text>option text</text>
  <comment>comment text</comment>
  <attachments/>
</option>
```

* `option`: Option object.
* `option[id]`: Option identifier as string.
* `option.text`: Option text as string.
* `option.comment`: Comment text as string. This comment will be displayed, if this comment is selected. If this options is deselected, then this comment will be hidden.

![image](uploads/03bfa70d1c7dfb4ef8b06e0eb7cd4b2e/image.png)

In the image above has the option "weekly" a comment "Amazing!".

# Readmore

To a [question](#questions) can some additional informations be attached, by using the readmore tag:

```xml
<question id="question_id" type="question_type" hidden="false">
  ...
  <readMore>Additional text information</readMore>
</question>
```

![image](uploads/3908b2e83dd384ed903eea49d78139c0/image.png)

In the image above has a question an additional information with "This is an example of easy math multiplication".

# Instructions

Instructions are additional informations or tips for a question. The instruction text is a html page itself. Thus make sure you use the corrrect character entities for html tags and suchlike:

```xml
<instruction>
  <text>html instruction page.</text>
</instruction>
```

# Logic and Library

A coach can react to user actions using logic code, which is written in the Standard Coach Language (SCL), more informations can be found [here](https://gitlab.fhnw.ch/SMESEC/coach_cruiser/-/wikis/Standard-Coach-Language).
The logic code is always appended as metadata:

```xml
<metadata key="_cysec.logic">
  <mvalue key="default">
    <stringValue>Logic code</stringValue>
  </mvalue>
</metadata>
```

Logic can be appendend to a [questionnaire](#coaches) or a [question](#questions).

A library contained the coach langauge code at the beginning, but todays library only extend the Library Framework, which interprets the logic code. You can find more information about the library framework [here](https://gitlab.fhnw.ch/SMESEC/coach_cruiser/-/wikis/Library-framework-module).

# Hierarchy

Coaches can form a hierachy. To define this hierarchy, a coach must define it's parent coach, using the parent attribute inside the questionnaire tag:

```xml
<questionnaire id="coach_id" parent="parent_id">
  ...
</questionnaire>
```

Each coach has access to it's parent coach, but a coach has no direct access to it's subcoaches (childern).

# Internationalization

The default coach language is english. If you want to provide your coach in a different language, you can simply translate your texts inside the coach. A translated coach must have the same coach id as the default coach and an additional language attribute. The `language` attribute must be a two letter language code, acoording to the [ISO 639-1](https://datahub.io/core/language-codes) standard.

```xml
<questionnaire id="coach_id" language="language">
  ...
</questionnaire>
```

The translated coach file should be named as: `<coach_id>_<language>.xml`.

Following ids are *required* inside the translated coach and must be present:

- `questionnaire[id]`
- `questionnaire[language]`
- `questionnaire.questions.question[id]`
- `questionnaire.questions.question.options.option[id]`

And the following types and attributs can be *translated* inside the translated coach:

- `questionnaire[readableName]`
- `questionnaire[readableClass]`
- `questionnaire.description`
- `questionnaire.questions.question.text`
- `questionnaire.questions.question.readmore`
- `questionnaire.questions.question.instruction`
- `questionnaire.questions.question.options.option.text`
- `questionnaire.questions.question.options.option.comment`

All other types and attributs inside the translated coach are not needed and will be ignored.

A translated is added to the platform like a normal coach. For a detailed desscription, have a look [here](https://gitlab.fhnw.ch/SMESEC/questionnaire-platform/-/wikis/cache#add-a-coach).

If a translated coach is requested, then all translated types and attributes are merged into a copy of the default coach. Each question and option is mapped by their id. If a question, option or an attribut is not translated, then the default coach's are used.