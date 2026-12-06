# Petriflow

**Processes as objects. Models as software.**

Petriflow is a language for building software from **process-centric objects**. Every process is a class whose Petri net
defines the lifecycle of its objects, and together with their data, roles and behaviour forms one self-contained,
executable unit.

---

## Why Petriflow

Most systems describe business logic in one place and implement it somewhere else. Diagrams drift away from code, rules
hide in services, and nobody is quite sure how a case really moves.

Petriflow closes that gap. **The model is the application.** You describe what an object is, how it behaves over time,
who may act on it and how it works with other objects, and that description runs as is.

- **One artefact.** Specification, implementation and running system are the same document.
- **Precise by design.** Behaviour rests on Petri nets, a formal model with a mathematical foundation, so concurrency,
  choice and synchronisation are unambiguous and verifiable.
- **Modular.** Applications are built from autonomous process types instead of one global, ever-growing flow.
- **Ready for AI.** An explicit, validated structure makes Petriflow models a natural target for AI-assisted design,
  generation and change.

---

## The idea: Process-Centric Objects

Petriflow implements the **Process-Centric Objects** paradigm.

| Object-oriented world    | Petriflow                                                         |
|--------------------------|-------------------------------------------------------------------|
| Class                    | **Process**: a blueprint with data, roles, actions and a workflow |
| Object                   | **Case**: a running instance with its own state and data          |
| Methods                  | **Tasks**: the work that moves a case forward                     |
| Object lifecycle         | **Petri net**: defines which tasks are possible and when          |
| Messages between objects | **Actions**: create, find, update and synchronise other cases     |

Every case is a living object. It knows its current state, holds its own data and offers exactly the tasks that are
possible right now, to exactly the people allowed to do them. An application is a network of such objects cooperating
with each other.

---

## What a process is made of

A Petriflow process is one XML document built from four layers.

### 1. Workflow: *when*

A Petri net of **places** (states) and **transitions** (tasks), connected by **arcs**. Tokens in places mark where a
case currently is. Besides regular arcs, Petriflow supports read, inhibitor and reset arcs, and arc weights can be
driven by data, which is how decisions route a case.

### 2. Roles: *who*

**Roles** group users, and each task declares which roles may perform, assign, finish, cancel, view or delegate it. When
access depends on the individual case (its owner, its assignee), **actor references** grant permissions to the users
stored in that case.

### 3. Data: *what*

**Data fields** are declared once per process and shared by all tasks of a case. Each task decides how a field appears
on its form: editable, required, visible, hidden and more. Field types cover text, numbers, dates, selections, files,
users, buttons and references to other tasks, cases and processes.

### 4. Actions: *how*

**Actions** are pieces of code attached to events on the process, the case, a task or a data field, each with a *pre*
and a *post* phase. They compute values, change form behaviour, route the flow, run automatic steps and talk to other
processes.

---

## How it runs

1. **Deploy** a process to the engine. It becomes a class you can instantiate.
2. **Create a case.** The initial marking puts the case in its start state.
3. **Tasks appear** for every enabled transition, visible only to users with the right roles.
4. **A user assigns and finishes a task.** Tokens move, data is saved, actions run, and new tasks appear.
5. **Automatic tasks** run on their own as soon as they are enabled, or at a scheduled time.
6. **Cases interact.** Actions create, find and update cases of other processes, and forms can embed tasks from related
   cases.

Each case keeps the process version it was created with, so you can evolve processes without breaking work in progress.

---

## A first look

A leave request: anyone can submit, a manager decides.

```xml
<document>
    <id>leave_request</id>
    <title>Leave request</title>

    <role>
        <id>manager</id>
        <title>Manager</title>
    </role>

    <data type="text">
        <id>reason</id>
        <title>Reason</title>
    </data>
    <data type="boolean">
        <id>approved</id>
        <title>Approve</title>
    </data>

    <transition>
        <id>submit</id>
        <label>Submit request</label>
        <!-- form: reason (required) -->
    </transition>

    <transition>
        <id>decide</id>
        <label>Decide</label>
        <roleRef>
            <id>manager</id>
            <logic>
                <perform>true</perform>
            </logic>
        </roleRef>
        <!-- form: reason (visible), approved (editable) -->
        <!-- action: route to accepted or rejected -->
    </transition>

    <!-- places: created → submitted → accepted | rejected -->
</document>
```

Simplified for readability. See the [examples](https://petriflow.org/#/examples) for more.

---

## What to expect

**You will:**

- think in business objects and their lifecycles, not in screens and endpoints;
- get working forms, task lists, permissions and case management straight from the model;
- write code only where it adds value, in small actions tied to concrete events;
- validate your models before they ever reach production.

**Petriflow is a good fit for:**

- applications where work moves through people, states and approvals;
- systems with many related objects, such as orders, invoices, requests, contracts or claims, that must stay in sync;
- domains where rules change often and must stay transparent and auditable.

---

## Get started

| Step                          | Where                                                                                                                  |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------|
| **Design** processes visually | [Netgrif Builder](https://builder.netgrif.com)                                                                         |
| **Run** them                  | [Netgrif Application Engine](https://github.com/netgrif) (self-hosted) or [eTask](https://etask.netgrif.cloud) (cloud) |
| **Explore** the source        | [github.com/petriflow/petriflow](https://github.com/petriflow/petriflow)                                               |

---

Petriflow language definition is a part of the research project **Requirements and formal definition of a low-code language based
on
object-centric processes** -
[LowcodeOCP](https://vvi.gov.sk/podporene-projekty/requirements-and-formal-definition-of-a-low-code-language-based-on-object-centric-processes).

The research project is funded by the EU NextGenerationEU through the Recovery and Resilience Plan for Slovakia under
the project No. 09I03-03-V04-00493

![NextGenerationEU and the Recovery and Resilience Plan for Slovakia](_media/LOGA_PROJEKTY_R2R4.jpg)