tagline: 
Processes as objects. Models as software.

short:
Petriflow is a language for building software from process-centric objects: every process is a class whose Petri net
defines the lifecycle of its objects, and together with their data, roles and behaviour forms one self-contained,
executable unit.

long:
Petriflow implements the Process-Centric Objects paradigm. Systems are not described as one global process spanning the
whole organisation. Instead, they are composed of modular, autonomous process types. Each Petriflow process acts as a
class: it brings together data fields, roles and permissions, event-driven actions, and a Petri net that governs the
entire lifecycle of its instances. Every case created from a process is an object with its own state, its own data and
its own currently available tasks. Because the lifecycle rests on Petri nets, which have a precise mathematical
foundation, behaviour such as concurrency, choice and synchronisation is unambiguous and can be verified. Objects work
together through well-defined interactions: they create, find, update and synchronise with instances of other processes,
and an application emerges as a network of cooperating process-centric objects. The same model is the specification, the
implementation and the running system, which connects business process management and software engineering in a single
artefact. This explicit, verifiable structure also makes Petriflow models a natural foundation for AI-assisted design
and evolution.