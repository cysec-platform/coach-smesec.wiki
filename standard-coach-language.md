SCL Is the coach scripting language to provide scoring, add badges or recommendations and describe question sequence. SCL is placed in metadata attributes on question and coach objects within the coach XML. At the moment, the parser supports a couple of basic operations (AND, OR, IF) and a few commands (addBadge, revokeRecommendation, isAnswered). For a full list of commands, see the Commands.java file in the coach_cruiser repository.

The SCL is a type-safe language, meaning if you provide a numeric value to an argument that is expected to be a string, the parser will throw an ExecutorException. However, the code is not compiled but evaluated at runtime. Therefore one must be careful to be compliant with the syntax as there is no support from the IDE to assist you.

## basic syntax

The SCL syntax consists of three elements:

1. Condition
1. Label
1. Lines A logic block is only executed if the expression in (1) evaluates to TRUE. You may use some a command such as isAnswered("q20") for this or use boolean values (TRUE) directly. The label serves the purpose of identifying groups of logic. Note that only the first label that evaluates to true is executed! Therefore it is paramount to carefully name the logic blocks. The lines part contains the commands to be executed. This can be a single line or multiple lines grouped within curly brackets (as shown in the example below).

```xml
<metadata key="_cysec.logic">
        <mvalue key="preQuestion">
            <stringValue>
                TRUE : preQuestion : {
                    addScore("preScore", 10);
                };
            </stringValue>
        </mvalue>
</metadata>
```

**Note: The label doesn't allow some characters such as "-". To err on the side of caution: Only use camelCase-style labels, e.g., TroopsBadge or companyQ70o1. A label such as "company-q50" will throw an error:**

```
6-Dec-2019 10:44:40.848 SEVERE [http-nio-8888-exec-7] eu.smesec.library.AbstractLib.getNextQuestion Error querying next question
 Parser throws exception: expected ":" (elected("company-q60o1") : q60^^^-company : {
                            setHidden("company-q70", FALSE);
                        };
```

Here is a more real-world example of a logic block. If question option q10o3 is selected, a recommendation is added.

```
isSelected("q10o3") : q10o3 : {
    addRecommendation("TieUpLooseEnds", 1, "lib-demo-sub,q10", "TestAlt", "Tie up loose ends", "Consider answering this question", "TextLink", "app/coach.jsp?fqcn=lib-company.lib-subcoach-backup.A&amp;question=demo-q10");
    };
```

## coach level logic

At the coach level, you can run logic in three different phases of the coach life cycle. The *onBegin* routine of the coach is executed once in the lifetime of a coach. This is the perfect spot to create all badges and recommendations that you need in the coach (read more about that in the next section).

```xml
<metadata key="_cysec.logic">
    <mvalue key="onBegin">
        <stringValue>
            TRUE : onBegin : {
                    addScore("myBeginScore", 99);
                    addBadge( "ServerSavior", <rest of fields omitted>);
                    addBadgeClass( "ServerSavior", <rest of fields omitted>);
                };
        </stringValue>
    </mvalue>
</metadata>
```

If a question changes, the library runs the onResponseChange routine. This routine, in turn, triggers the *preQuestion* logic, then runs logic which was defined on question level, and then runs *postQuestion*. postQuestion is the perfect spot to verify all conditions to award badges/recommendations or set the next question to be displayed.

```xml
<metadata key="_cysec.logic">
        <mvalue key="preQuestion">
            <stringValue>
                TRUE : preQuestion : {
                    addScore("preScore", 10);
                };
            </stringValue>
        </mvalue>
        <mvalue key="postQuestion">
            <stringValue>
                TRUE : postQuestion : {
                    addScore("postScore", 20);
                };
            </stringValue>
        </mvalue>
    </metadata>
```

## parent relation

A coach may choose to assign score values, badges/recommendations to his parent instead of its own context. To achieve this, simply add "parent." before the actual command:

```
TRUE : postQuestion : {
    parent.addScore("someScore", 20);
};
```

The command runner will know that the "someScore" of the parent should be increased by 20.

## Badges

Badges may be created and awarded or revoked using the standard coach logic (SCL). The usage is quite straightforward. However, a few caveats have to be taken into account. Below is a code example that defines the sequence in which the commands to award a badge must be executed. First, a badge instance is created using *addBadge()*. This badge represents the "unawarded" state of a badge (which usually displays as a grey icon). Second, a badge class is created using *addBadgeClass()*. A badge may have several classes, which can be arbitrary names but only awarded to one at a time. It lies in the responsibility of the coach designer to draft a sensible class system. Note that the first parameter must be equal to the badge that should be eligible to be awarded to that class. Lastly, a badge can be awarded using *awardBadge()*, which uses the IDs of both the badge and the badge class.

```
addBadge( "ServerSavior", 1, "assets/images/serversavior.svg", "", "Not assigned yet", "lib-backup,q20" );
addBadgeClass( "ServerSavior", "Bronze", 1, "assets/images/serversaviorbronze.svg", "", "Superman of servers", "lib-backup,q10");
awardBadge("ServerSavior", "Bronze");
```

- `ServerSavior` is the id of the badge.
- `Bronze` is the class of the badge
- `1` is the order of the badge. The badges are ordered ascending.
- `assets/images/serversavior.svg` is the image of the badge.
- `assets/images/serversaviorbronze.svg` is the image path of the badge class.
- `""` is the image alt of an image.
- `Superman of servers` is the name of the badge
- `lib-backup,q10` is the URL link, but this argument is deprecated.

![image](https://gitlab.fhnw.ch/SMESEC/coach_cruiser/-/wikis/uploads/d667a073dd26cb5f51991608694e0f9d/image.png)

## Recommendations

Similar to badges though much simpler are recommendations. Recommendation can be created using *addRecommendation()* and removed using *revokeRecommendation()*. Obviously, you can't remove a recommendation that hasn't been assigned yet.

```
addRecommendation("TieUpLooseEnds", 1, "lib-demo-sub,q10", "TestAlt", "Tie up loose ends", "Consider answering this question", "TextLink", "app/coach.jsp?fqcn=lib-company.lib-subcoach-backup.A&amp;question=demo-q10");
revokeRecommendation("TieUpLooseEnds");
```

- `TieUpLooseEnds`: is the id of the recommendation.
- `1` is the order of the recommendation. The recommendations are sorted in ascending order.
- `lib-demo-sub,q10` was the image, but this argument is deprecated.
- `TestAlt` was the alt image, but this argument is deprecated as well.
- `Tie up loose ends` is the title of the recommendation.
- `Consider answering this question` is the description of the recommendation.
- `TextLink` was the URL text, but this argument is deprecated.
- `app/coach.jsp?fqcn=coach-company.coach-subcoach-backup.A&amp;question=demo-q10` is the link of the recommendation. This is an internal link to the coaching platform. More information can be found [here](https://gitlab.fhnw.ch/SMESEC/questionnaire-platform/-/wikis/framework/overview). If you want to redirect to an external link, then you have to add `ext` as a prefix: For example, `ext www.google.com`.

![image](https://gitlab.fhnw.ch/SMESEC/coach_cruiser/-/wikis/uploads/512fef7c17361a6ded227aac22ced6b9/image.png)

## Scoring

![image](https://gitlab.fhnw.ch/SMESEC/coach_cruiser/-/wikis/uploads/374f635818d86c13b1cba76cdd63c997/image.png) Using SCL, you can also modify the scores of a coach. The platform currently uses "UUscore" "strength", "knowhow" and "fitness" on the Dashboard. It is not possible to modify "fitness" because this metric is a ratio of how many interactions with questions have taken place within the last 30 days. For all others, however, you may use *addScore* to either add or subtract the values.

![image](https://gitlab.fhnw.ch/SMESEC/coach_cruiser/-/wikis/uploads/5d17d4872136646d8ce71b7c7842a618/image.png)

Note that it's eminent to define first how the questions contribute to the scoring and skills. A question doesn't have to add to a certain skill, but it can if a question does modify a score, it necessary to increase the maximum value of that skill as well. If the maximum value and the values awarded differ, it would be possible to either reach more points than possible or vice versa, not ever reach full score. The code listing below shows the block that must be added to a question adding to a skill.

```
TRUE : default : {
    addScore("knowhowMax", 1);
    addScore("uuMax", 3);
};
```

Do add it with a condition of TRUE so that the logic is always executed. For the actual modification, use the proper condition that must hold for the score to be increased or decreased. The block below subtracts from a score.

```
isSelected("q10o1": q10o1: {
    addScore("strength", -20);
};
```

Apart from adding and subtracting to a score, you can also cap the score at a certain value. This will lock the display of a skill/score at the defined value. However, the library still keeps track of other questions that contribute to the score. Once the value cap is removed, the value will calculate the sum of all contributions.

There is no corresponding command "removeCap" because coach logic is reevaluated when a question changes. That means the cap on a skill is removed once the condition that implied the cap does not hold anymore.

```
isSelected("q10o3") : q10o3 : {
    capScore("knowhow", 100);
};
```

Remember what was mentioned about the lifecycle of the coach: The question logic is executed only if onResponseChange is invoked. This happens when a question is *modified*. If a user clicks through the question, no logic is executed!

## Visibility

Questions are hidden by default. To make them visible (or hide again), make use of the *setNext* command. See the below example for the syntax and read more about the semantics of the command in JavaDoc. Beware: Once visible, the question will always be shown in the list of active questions. If the visibility is based on a condition, it's necessary to hide the question using a default logic line. The below code is a neat example of how to do that. If option q30o2 is selected, 35 will be visible. On the other hand, if any other option is selected, the TRUE line will be executed and unhide q35 again.

```
isSelected("q30o2") : q30Next : setHidden("q35", FALSE);
TRUE : q30Next : {
    setHidden("q40", FALSE);
    setHidden("q35", TRUE);
}
```

## Set next

Normally the platform displays questions in the order of definition within XML - Not the order of the question ids! Hidden questions won't be displayed. It is possible, though, to manually define the next question that should be displayed. Using *setNext*, the library will remember which question should follow after the currently processed question. Note that it is not necessary to remove the *next* in case the condition does not hold anymore - as it would be the case with Visibility settings. The library will reevaluate the logic when the answer changes and set the *next* if appropriate.

```
isSelected("q20o1") : q20Next : setHidden("q30", FALSE);
isSelected("q20o3") : q20Next : setHidden("q30", FALSE);
TRUE : q20Next : setNext("q160");
```

## Subcoaches

Coaches may launch new so-called sub-coaches by using the createSubcoach command. The command takes two arguments 1) the id of the coach to instantiate as defined in the XML file. 2) The desired name of the answer file. By default, this should be the id of the coach itself. However, if multiple instances of the coach will be created, name the answer files individually.

```
TRUE : default : {
    createSubcoach("lib-subcoach-backup", "A");
};

Note that a sub-coach must have the "parent" attribute set to the ID of its parent coach. Otherwise, the platform will throw an exception. The following XML excerpt shows an example. A sub-coach may only be instantiated by its parent.
```