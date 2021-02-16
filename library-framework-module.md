The lib_framework module of the coach_cruiser repo is the middleware between coaches and the coaching platform. It is the source of truth for scores, executor of coach logic, and navigator for pathing. See below the module structure of the library framework.

![image](uploads/50b7d677e34e55d8919473b49fd71baf/image.png)

## Life cycle
The Library interface defines a set of methods that coordinate how the CySec platform and Libraries interact. Usually, a concrete Library doesn't need to deal with scoring or state updates as the AbstractLib manages these housekeeping tasks. However, the AbstractLib offers hook methods for the concrete libraries to run custom routines for each of the methods defined in the Library interface. That way, a library may create custom metadata during an onResponseChange hook or when a Coach is resumed.

It is also essential to know that...

```
protected abstract void onResumeHook(String qId);

protected abstract void initHook(String id, Questionnaire questionnaire, ILibCal libCal);

protected abstract void onResponseChangeHook(Question question, Answer answer);

protected abstract void onBeginHook();

protected abstract void onBeginBlockHook(String blockId);

```

## CAL access
Libraries do not receive full access to the mighty CAL API. Instead, the platform injects a scaled-down, mostly read-only subset called ILibCal. The PersistanceManager needs this reference to save or delete metadata such as Badges/Recommendations.

![image](uploads/0ccdc5359ec522fcba25a23b7c6eb78f/image.png)

## Query methods
The platform needs to consult the library to determine the first, last, and next questions in a coach. This query is done every time a user changes an answer or navigates back or forth, as the state may have changed by another user.

```
    public List<Question> peekQuestions(Question question)

    public Question getLastQuestion()

    public Question getFirstQuestion()

    public Question getNextQuestion(Question question, FQCN fqcn)
```

The getNextQuestion method returns null if the user has reached the last question of the coach.

## Score mechanism
A coach caches the information about its state in the ExecutorContext object. This object has a dedicated object for the management of badges, recommendations, and scores. The scoreFactory offers an interesting feature, which is parent context modification. The platform [wiki article](https://gitlab.fhnw.ch/SMESEC/questionnaire-platform/-/wikis/cache) about the cache mentions more about the details involving the class loading hierarchy. A coach can add or subtract scores either to his values or those of his parent. The [overview page] (https://gitlab.fhnw.ch/SMESEC/coach_cruiser/-/wikis/Overview) explains how to do this.

## Badges & Recommendations
Both the Badge and RecommendationFactories behave similarly in creating, updating, and deleting their values. Both assign a Listener that implements the respective Listener interface, which is the PersistanceManager. This listener will be notified about changes with a ChangeType Enum that indicates what has happened. The listener will only be notified, though, if the awarded badge f.e is not equal to the currently assigned class. In other words: The library prevents calls from overwriting an existing badge to save I/O.
```
public enum ChangeType {ADDED, CHANGED, REMOVED };
```

In the handler method, the PersistanceManager calls the CAL methods to create/delete/update the metadata.

## Logic execution
talk about coachContext object
During the onResponseChange, GetNextQuestion, and onBegin lifecycle, logic in the form of commands is executed. This task is done by the LogicRunner class. The Commands are state-agnostic but need information about the question to execute. The LogicRunner collects the current state information, such as questionnaireId, answer, question id, and packs them up nicely into a CoachContext object for the Commands. 

