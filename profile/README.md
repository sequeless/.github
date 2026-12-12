<p align="center">
  <a href="https://sequeless.org"><img src="images/banner.png" width="1000" alt="Sequeless: knowledge that does the work"></a>
</p>

Define your business objects once, in an ontology. Sequeless keeps their state, answers queries over it, and reacts to what changes.

**[sequeless.org](https://sequeless.org)** · **[Run the prototype](https://github.com/sequeless/sequeless-prototype)** · **[Glossary](https://github.com/sequeless/sequeless-prototype/blob/main/GLOSSARY.md)**

## How it works

- **Describe.** Types, properties, relationships and rules live in OWL and SHACL.
- **Use.** One generic REST API serves Browse, Read, Edit, Add and Delete for every type.
- **React.** Automation turns data and events into commands and side effects.

## Modules

### Foundation

- [sequeless-kernel](https://github.com/sequeless/sequeless-kernel): Identity and value types shared by every module.
- [sequeless-ontology](https://github.com/sequeless/sequeless-ontology): The domain ontology model: OWL and SHACL contracts.
- [sequeless-expression](https://github.com/sequeless/sequeless-expression): Sandboxed expressions for guards, values and templates.

### Read

- [sequeless-filter](https://github.com/sequeless/sequeless-filter): A text query language that parses to a filter tree.
- [sequeless-query](https://github.com/sequeless/sequeless-query): Browse, Read and index preparation.
- [sequeless-knowledge](https://github.com/sequeless/sequeless-knowledge): Read-only deduction over Sequeless data.

### Write

- [sequeless-store](https://github.com/sequeless/sequeless-store): Object state, outbox, validation and the Postgres adapter.
- [sequeless-automation](https://github.com/sequeless/sequeless-automation): Triggers, timers and the actions a transition runs.

### Tooling

- [sequeless-build](https://github.com/sequeless/sequeless-build): Parent POM, BOM, workflows and Renovate preset.
- [sequeless-template](https://github.com/sequeless/sequeless-template): The starting point for a new Sequeless repo.

### Application

- [sequeless-prototype](https://github.com/sequeless/sequeless-prototype): The REST API and UI that put the modules together.

## More

- [sequeless-home](https://github.com/sequeless/sequeless-home): shared agent guidance and pointers to the other repositories.
- [sequeless.github.io](https://github.com/sequeless/sequeless.github.io): the source of [sequeless.org](https://sequeless.org).

## Why the name?

Sequeless is a nod to SQL-less. You describe your business once, in an ontology, and then work with it, so you do not write SQL to get at your knowledge. [Read more](https://sequeless.org/about/).
