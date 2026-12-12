# WorldModeler03 ontology design

## Purpose and scope

`WorldModeler03.rdf` defines a reusable, real-world-oriented RPG world model.
It covers ordinary entities, agents, places, buildings, relationships,
organizations, resources, events, goals, and plans. The core is limited to
concepts useful for role-playing worlds; it does not assume magic, aliens,
hauntings, or any other genre-specific premise.

The ontology describes types and relations. It does not contain a particular
game's NPCs, rules, quest data, or world history, and it does not execute plans.
An event is an occurrence distinct from its participants and effects; a
committed event records a world change, while rules and the runtime decide
whether a proposed plan step becomes one.

The RDF keeps the existing entity vocabulary namespace from the preceding
version so existing class and property identifiers remain recognizable. The
ontology document is labeled `WorldModeler03`. Avoid loading this ontology
alongside an older definition of the same terms unless the resulting combined
axioms have been checked.

## Module boundaries

The RDF provides the shared base and broadly reusable domain vocabulary. A
game should compose it with only the optional modules it needs:

| Optional module | Example extensions |
| --- | --- |
| Economy and production | markets, prices, supply, contracts, crafting, extraction |
| Equipment and combat | equipment slots, weapon classes, condition, combat effects |
| Social and romantic drama | courtship customs, commitments, reputation, family expectations |
| Fantasy | magic, spells, curses, supernatural species and places |
| Thriller and detective noir | cases, evidence, leads, witnesses, suspects, investigations |
| Science fiction | spacecraft, star systems, advanced technology, artificial life |
| Horror | fear, hauntings, occult practices, contamination, survival pressure |

These are extension examples, not mandatory dependencies or complete modules.
Each future module should declare its dependencies, stable identifiers,
constraints, rules, version, and migration behavior. It should specialize
shared `Entity`, `Agent`, `Place`, `Event`, `Relationship`, `Resource`, `Goal`,
and `Plan` concepts rather than redefining them. The base deliberately does not
make genre assumptions about motives, morality, relationship rules, or physical
laws.

## Core entity and relationship model

- `Entity` is the identity-bearing root. `stableId`, `name`, and `description`
  separate identity from mutable or localized display text.
- `Agent` specializes `LivingEntity`; `PlayerCharacter` and
  `NonPlayerCharacter` specialize `Agent`. An agent can hold beliefs, goals,
  intentions, and plans.
- `Organization` is an entity with members, roles, goals, resources, and
  optional governance. Social, economic, political, military, and religious
  organizations can specialize it. Membership is represented by
  `hasMember`/`memberOfOrganization`, not by physical part-of relations.
- `Relationship` is a reified entity. It can have multiple participants, a
  subject and object for directed relations, a relationship type, strength, and
  a validity interval. This allows different relationships between the same
  participants to coexist and change over time.
- `Place` is a general entity location. Natural places, artificial areas,
  buildings, streets, and building sections specialize it. `hasLocation` and
  `containsEntity` represent current spatial containment; world events record
  changes.
- `aggregationOf` is a transitive, indirect part relation. Use the simple
  `directAggregationOf` for direct membership and cardinality restrictions.
  Social membership uses its own properties and should not be inferred from
  physical composition.

The ontology does not treat an OWL cardinality restriction as a database
completeness check. OWL uses an open-world assumption, so a reasoner may satisfy
a minimum by inferring an unnamed individual. Validate explicit game records
with application checks or a constraint language such as SHACL.

## Buildings and usable sections

A `Building` can contain one or more `BuildingSection` instances through
`hasSection`. A section can have multiple `FacilityRoles` enum values, so
function is not forced into a single building subtype. The class hierarchy is:

- `FacilityRoles` is an `EnumAlike`.
- `FacilityRole` is a subclass of both `FacilityRoles` and `EnumItem`.
- Each concrete role class, such as `SavePointRole` or `MarketRole`, subclasses
  `FacilityRole` and therefore is also an `EnumItem`.

The actual values attached to a section are named individuals, such as
`SavePoint` (an instance of `SavePointRole`) and `Market` (an instance of
`MarketRole`). The `FacilityRoles` set is intentionally extendable, not a
closed enumeration: a genre module can add a role class under `FacilityRole`
and a named enum item of that class. For example, a fantasy module could define
`EnchantmentChamberRole` and an `EnchantmentChamber` value without changing the
building hierarchy. The base includes values for:

- save points and restore points;
- markets and trade posts;
- council rooms;
- laboratories;
- inns and storage.

For example, one building may contain a market hall and a council room, while
another has a laboratory and a save point. A game's rules determine what each
role permits and who can use it. A section's role is not itself proof that an
agent has access or that a service is currently available.

## Goals, preferences, intentions, and plans

`Goal` represents an agent's or organization's desired world condition, not
just a task label. It can record:

- its owner, subject, target, and intended beneficiaries;
- a desired `WorldCondition`;
- `Requirement` instances for needed resources, relationships, entities, or
  places;
- a motivation category and a means orientation;
- agent-specific preferences, priority, confidence, and status.

`MeansOrientation` distinguishes self-interested, prosocial, and mixed means.
These are descriptive preferences, not universal moral judgments. Motivation
categories include resource acquisition, economic gain, relationship
formation or alteration, political sovereignty, military power, opposition
removal, reducing another party's power, empowering or nourishing others, and
renewable-resource stewardship.

An `AgentPreference` captures a subjective preference for a condition and its
weight. A `Belief` captures what an agent believes about a condition, its
source, confidence, recording time, and knowledge status (known, suspected,
rumored, or disputed). Subjective belief must not be conflated with
authoritative world state.

An `Intention` links an agent to a goal and a plan. `Plan` pursues one or more
goals and consists of ordered `PlanStep` instances. Steps can declare:

- preconditions and expected effects;
- required resources or relationships;
- target entities, relationships, and places;
- a proposed event to submit to normal validation and commit.

This supports plans that acquire resources; create, end, or alter relationships;
negotiate economic agreements; seek political sovereignty or military
influence; weaken an opponent; empower or nourish another agent; or change an
area. Goals and plans have separate lifecycle statuses. A plan is an
intention/proposal, not an instruction to mutate world state directly.

### Example plan shape

An NPC might create a goal to secure a renewable timber supply for its guild.
The goal can target a forest, name the guild as beneficiary, and specify a
desired condition such as a sustainable supply agreement. Its requirements
can include access to the forest, tools, and an agreement with the local
authority. Its motivation can be economic gain, while its means orientation
can be self-interested, prosocial, or mixed. A plan may then propose steps to
negotiate access, establish a harvesting contract, and replant an area. Each
step records expected effects; the runtime validates and commits resulting
events. A different NPC can form a conflicting goal to protect the same forest.

## Resources, goods, ownership, and trade

`Resource` and `Item` remain reusable base concepts. The ontology adds
specializations for equipment, weapons, food, raw and industrial materials,
brewing ingredients, catalysts, precious items, deposits, stock, and
inventories. These categories are not mutually exclusive by default.

`ResourceDeposit` represents a source in a place; `ResourceStock` represents a
measured quantity of a resource at a place. This separates the deposit from
extracted inventory. Ownership (`ownedBy`), custody (`heldBy`), location,
inventory contents, and organizational control are separate relationships.

`TradeTransaction` is an event with buyer, seller, item, currency, and amount.
`PriceQuote` records an item's currency and numeric amount; the legacy `price`
relation only identifies a currency denomination. Whether an item is currently
tradeable remains a game rule, not an automatic consequence of its type.

## Events, consequences, and decision-making

`Event` records an occurrence, actor, target, place, time, status, changed
conditions, and causal event links. Events may be authored, player-driven,
agent-driven, scheduled, or generated; detailed source policies are runtime
concerns. Derived facts and proposed consequences should retain rule
provenance outside the simple class/property vocabulary.

Agent and group decisions should use their own goals and beliefs. A rule may
propose an alliance, contract, rebellion, or other event; it must not make that
outcome inevitable merely because it is plausible. Player intervention and
automatic conflict resolution follow the policies in the design documents.
Collective governance remains an optional sub-plugin; it should produce normal
event proposals and never bypass validation.

## Protégé and validation guidance

Open [WorldModeler03.rdf](../../ontologies/protege/WorldModeler03.rdf) in
Protégé and select a class or object property to inspect its hierarchy and
restrictions. Important constraints in this version use simple properties:

- `Relationship` has at least two `hasParticipant` entities.
- `CompositeItem` has at least one direct `Item` part.
- `Plan` pursues at least one `Goal` and has at least one `PlanStep`.
- `Goal` has at least one desired `WorldCondition`.

The transitive properties `aggregationOf` and `sourceOf` are reserved for
closure/inference. Do not use them in cardinality restrictions or declare them
asymmetric or irreflexive. Use `directAggregationOf` and `directSourceOf` for
direct facts and simple-property constraints.

Before adopting the vocabulary in a game, check:

1. RDF/XML parsing and OWL 2 DL profile conformance in the selected Protégé
   reasoner.
2. Whether each asserted class/property combination has the intended inferred
   types, especially around domain and range declarations.
3. Whether a separate closed-world validator is needed for required explicit
   fields, IDs, numeric bounds, deadlines, and record completeness.
4. Whether sample worlds can compose the desired setting modules without
   duplicate identifiers or incompatible constraints.

The ontology is a starting schema, not a claim that all runtime, migration, or
setting-module requirements are implemented.
