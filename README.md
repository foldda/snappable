# Building Binary-Portable Software Components

**Build a component once. Compile it once. Host the same compiled component unchanged in different Snappable-compatible runtimes.**

Snappable is an open-source framework that defines a common contract for building applications from independently developed software components. It standardises how components connect to their host runtime, allowing components to depend on the vendor-neutral Snappable API rather than on a particular application's API or domain-object model.

Different runtimes can have different internal data models, execution flows, and application architectures while supporting the same contract for loading, connecting, and executing compiled Snappable components.

The **Component Developer Kit** and **SnapFusion** demonstrate this capability today: a component developed and tested in the Developer Kit can be loaded and used in SnapFusion without recompilation or source-code changes.

## Contents

- [The Problem](#the-problem)
- [The Breadboard Analogy](#the-breadboard-analogy)
- [Portability, Data-compatibility, and Interchangeability](#portability-data-compatibility-and-interchangeability)
- [How Snappable Works](#how-snappable-works)
- [Demo: Portable Components Across Runtimes](#demo-portable-components-across-runtimes)
- [Who Snappable Is For](#who-snappable-is-for)
- [Related Technology](#related-technology)
- [Get Involved](#get-involved)
- [Contact](#contact)

## The Problem

Plugin systems make applications extensible, but their components normally belong to one host. A Visual Studio Code extension is built for Visual Studio Code; a Photoshop plugin is built for Photoshop. Each depends on its host's API, lifecycle, and often its domain-object model.

Even when a component's underlying function would be useful elsewhere, moving it to another host normally requires an adapter, source-code changes and recompilation, or a complete rewrite.

Snappable separates the component from the runtime implementation. A component targets one common Snappable contract, and any compatible runtime implements the corresponding hosting contract. This makes the compiled component **host-neutral** and **runtime-portable**, subject to compatible Snappable contracts, platform targets, and dependencies.

## The Breadboard Analogy

Snappable takes its central analogy from the electronic breadboard, a platform for prototyping circuits using independently manufactured electronic components.

<p align="left">
  <img src="img/breadboard.png" width="350" alt="Electronic components connected on a physical breadboard">
</p>

A physical breadboard provides standard connection points into which compatible electronic components can be plugged. Different breadboards may connect those points into different circuits, but compatible components do not need to be redesigned for each breadboard.

Snappable applies the same separation to software:

| Breadboard concept | Snappable equivalent |
|---|---|
| Electronic component | Compiled Snappable component |
| Standard connection points | Snappable component–runtime contract |
| Electrical signals | RDA containers |
| Component's internal circuitry | Component's internal object model |
| Signal conversion at a component boundary | Charian `IRda` conversion |
| Wired breadboard | Snappable-compatible runtime |
| Completed circuit | Component-based application |

The Snappable framework defines the standard component connections. A runtime implements a particular wiring arrangement by loading, configuring, connecting, and executing components.

Just as a breadboard does not determine whether an electronic circuit is functionally correct, Snappable does not guarantee that connected software components are functionally compatible. Developers must still select suitable components and design the application.

## Portability, Data-compatibility, and Interchangeability

These terms describe distinct aspects of the Snappable component model and clarify what the framework provides versus what depends on individual components.

| Term | Meaning in Snappable | Provided by Snappable? |
|---|---|---|
| **Portable** | The same compiled component can run unchanged in different compatible runtimes. | Yes — a core purpose |
| **Data-compatible** | Connected components understand compatible data representations and meanings. | Depends on their data contracts |
| **Functionally interchangeable** | One component can replace another in the same application role without disrupting the application. | Only when their functional and data contracts are compatible |

**An important distinction:** Snappable standardises how components connect to runtimes; it does not make arbitrary components functionally equivalent or interchangeable.

Data-compatibility between components is still a requirement for an application. That is, components that understand compatible RDA representations can exchange data directly. Where their representations differ, an application may require a mapping or transformation component. Where two components fulfil compatible functional and data contracts, one may be substituted for the other without requiring changes to the surrounding application.

## How Snappable Works

Four elements work together in the Snappable architecture:

<p align="left">
  <img src="img/snappable_breadboard_diagram_2.png" width="700" alt="Two components connecting through the Snappable framework to a runtime that exchanges RDA data">
</p>

As in the diagram: 

- **Snappable component** contains a focused capability and owns its internal object model.
- **Charian (`IRda`)** converts between the component's internal object model and a neutral RDA container at the component boundary.
- **Snappable framework** defines the common contract through which compiled components connect to a runtime.
- **Snappable-compatible runtime** implements the contract, manages component lifecycle and execution, and transports RDA containers through its chosen data-flow structure.

The separation from the Snappable framework allows assembling independently developed components, potentially from different vendors, into applications without requiring the runtime to adopt their internal object models.

For example, Component A may use `DataModelX`, while Component B uses `DataModelY`. Each component handles its own conversion between its internal model and RDA. The runtime transports the resulting RDA containers without needing to reference or interpret either component's domain classes.

Charian's `IRda` interface provides the model-conversion mechanism:

```csharp
public interface IRda
{
    void FromRda(Rda rda);  // Reconstruct this object's state from an RDA container
    Rda ToRda();            // Represent this object's state as an RDA container
}
```

`ToRda()` converts an object's state into an RDA container. `FromRda()` reconstructs the object's state from an incoming container and reports an error when required values cannot be matched.

This approach is known as **self-binding**: an object resolves its own fields from the incoming RDA representation at runtime, rather than relying on a compiled schema shared with the host runtime.

This provides two levels of separation:

- **Runtime separation:** Components target the Snappable contract rather than a particular runtime implementation.
- **Data-model separation:** Components can maintain different internal object models while exchanging data through neutral RDA containers.

Schema independence does not eliminate the need for compatible data contracts. Components must still agree on the field meanings and representations required for successful communication.

Snappable standardises the component–runtime connection; it also allows (via self-binding) a component and its runtime to implement dynamic logic that targets compatible framework and platform versions, processor architectures, dependencies, and Snappable contracts. It means it's feasible to achieve binary component portability and exchangeability even across versions and platforms. 

## Demo: Portable Components Across Runtimes

Snappable is not merely an architectural proposal. Its API, runtime implementations, and components are functional today.

The following video demonstrates Snappable's central technical capability in practice: **the same compiled component can be used in different contract-compliant runtimes, not only in the runtime where it was originally developed and tested.**

<p align="left">
  <a href="https://www.youtube.com/watch?v=hI04P-XlbHU" target="_blank">
    <img src="https://img.youtube.com/vi/hI04P-XlbHU/maxresdefault.jpg" alt="Watch Snappable components being used without change across runtimes" width="600">
  </a>
</p>

Snappable-compatible runtimes can be developed independently by different vendors and can have very different architectures, interfaces, and execution models.

The **Snappable Developer Kit** is a reference runtime included in this repository. It serves as a component development tool, providing a visual, one-way pipeline where developers can configure, execute, and test Snappable components.

**SnapFusion**, [a closed-source runtime from Foldda](https://foldda.com/snapfusion/), demonstrates how the same component binaries can be used in a different runtime without recompilation, source-code changes, or adaptation to SnapFusion's internal domain-object model.

The following demo demonstrates how an ETL application can be assembled from pre-built Snappable components, illustrating component reuse and binary portability:

<p align="left">
  <a href="https://www.youtube.com/watch?v=l0DjAjVoESo" target="_blank">
    <img src="https://img.youtube.com/vi/l0DjAjVoESo/maxresdefault.jpg" alt="Watch an ETL application being assembled from Snappable components" width="600">
  </a>
</p>

The next demo demonstrates component configuration and collaboration, including how a component can be replaced by another that fulfils the same functional and data contracts:

<p align="left">
  <a href="https://www.youtube.com/watch?v=etm8vNLH4po" target="_blank">
    <img src="https://img.youtube.com/vi/etm8vNLH4po/maxresdefault.jpg" alt="Watch Snappable components being configured and interchanged" width="600">
  </a>
</p>

## Who Snappable Is For

Snappable serves three related audiences: **component developers** create portable building-block components, **runtime developers** create the runtime environments that host and connect them, and **application builders** compose working applications by wiring suitable components using a runtime.

### Component developers

Build focused software capabilities without tying them to one host application's domain model or proprietary plugin API.

- **Reach multiple runtimes:** Compile a component once and deploy the same binary unchanged to SnapFusion or another compatible runtime.
- **Preserve implementation independence:** Keep the component's logic and internal object model separate from runtime-specific classes.
- **Simplify development:** Build and test in the lightweight Component Developer Kit before using the component in a larger runtime.
- **Increase reuse:** Maintain one portable component instead of separate integrations for each compatible host.

See **[Building a Snappable Component](docs/Building-Components.md)** for the complete pattern, worked examples, and links to example components in this repository.

### Runtime developers

Create a specialised environment for hosting and composing portable components while exposing the same standard Snappable connection.

- **Reuse portable components:** Host compatible compiled components without requiring runtime-specific versions or recompilation.
- **Differentiate the runtime:** Provide a distinctive user interface, topology, or execution model while retaining component compatibility.
- **Avoid domain-model coupling:** Transport RDA containers without adopting or interpreting each component's internal object model.
- **Support varied applications:** Implement anything from a single embedded component to a linear pipeline or visual hierarchy.

See **[Implementing the Snappable Runtime API](docs/Implementing-the-Runtime-API.md)** for runtime-hosting guidance and the Component Developer Kit reference implementation.

### Application builders

Use a Snappable-compatible runtime to combine components into an application that meets a technical or business need. The runtime supplies the wiring; the application builder chooses the parts and designs the circuit.

- **Assemble applications faster:** Reuse existing components instead of implementing every capability from scratch.
- **Build at different scales:** Create anything from a single hosted extension to a processing pipeline or a hierarchical SnapFusion application.
- **Adapt the circuit:** Add mappings where data representations differ, or replace a component when another fulfils compatible functional and data contracts.
- **Focus on the outcome:** Concentrate on workflow design and validation while the runtime handles hosting, lifecycle, and data transport.

Snappable makes components structurally connect to a compatible application; the application builder remains responsible for choosing components that can work together correctly.

## Related Technology

Snappable builds on two other Foldda projects:

- [RDA](https://github.com/foldda/rda) provides the neutral data containers exchanged between components.
- [Charian](https://github.com/foldda/charian) converts a component's internal object model to and from RDA through its `IRda` interface, using a pattern called **self-binding**.

Components in this repository were originally developed for **SnapFusion**, [Foldda's commercial integration and data-processing platform](https://foldda.com/snapfusion/). However, because they implement the Snappable API, their compiled binaries can also be used in other compatible runtimes without recompilation or runtime-specific integration.

Together, these projects demonstrate how independently developed components can be made portable across different applications and runtimes, while allowing functional interchangeability wherever their contracts are compatible.

## Get Involved

Snappable provides an open foundation for building and sharing binary-portable software components. Developers can contribute by creating components, implementing compatible runtimes, or improving the framework and its supporting tools.

### Build and share components

Create focused components with clearly defined input, output, and functional contracts. Each reusable component expands the capabilities available to applications built on Snappable.

### Build runtimes

Explore different ways to host and connect the same compiled components, including visual designers, embedded pipelines, automated services, specialised tools, and other runtime environments.

### Improve tests and documentation

Help strengthen the framework through component, runtime, lifecycle, failure-handling, and cross-runtime portability tests. Additional examples and documentation will make Snappable easier to understand, evaluate, and adopt.

## Contact

Contact the project owner at contact@foldda.com with questions or enquiries.
