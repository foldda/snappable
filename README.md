# Snappable Components — Building Runtime-Portable Software 

**Build a component once. Compile it once. Host the same compiled component unchanged in different Snappable-compatible runtimes.**

Snappable is an open framework that defines a common contract for building applications from independently developed software components. It standardises the connection between a component and the runtime that hosts it, so the component depends on the vendor-neutral Snappable rather than on one particular application's API or domain-object model.

Different runtimes can offer completely different interfaces, execution models, and data-flow structures while exposing the same Snappable component connection. The **Component Developer Kit** and **SnapFusion** demonstrate this today: a component developed and tested in the Developer Kit can be loaded and used in SnapFusion without recompilation or source-code changes.

Snappable builds on two other Foldda projects:

- [RDA](https://github.com/foldda/rda) provides the neutral data containers exchanged between components.
- [Charian](https://github.com/foldda/charian) converts a component's own object model to and from RDA through its `IRda` interface using a pattern called **self-binding**.

## Contents

- [The Problem](#the-problem)
- [The Breadboard Analogy](#the-breadboard-analogy)
- [Snappable Components: Portability, Composability, and Interchangeability](#snappable-components-portability-composability-and-interchangeability)
- [Demo: Portable Components Across Runtimes](#demo-portable-components-across-runtimes)
- [Who Snappable Is For](#who-snappable-is-for)
  - [Component developers](#component-developers)
  - [Runtime developers](#runtime-developers)
  - [Application builders](#application-builders)
- [SnapFusion](#snapfusion)
- [Get Involved](#get-involved)
- [Contact](#contact)

## The Problem

Plugin systems make applications extensible, but their components normally belong to one host. A Visual Studio Code extension is built for Visual Studio Code; a Photoshop plugin is built for Photoshop. Each depends on its host's API, lifecycle, and often its domain-object model.

Even when a component's underlying function would be useful elsewhere, moving it to another host normally requires an adapter, source-code changes and recompilation, or a complete rewrite.

Snappable separates the component from the runtime implementation. A component targets one common Snappable contract, and any compatible runtime implements the corresponding hosting contract. This makes the compiled component **host-neutral** and **runtime-portable** within the supported Snappable and platform versions.

## The Breadboard Analogy

Snappable takes its central analogy from a breadboard used to prototype electronic circuits.

<p align="left">
  <img src="img/breadboard.png" width="350" alt="Electronic components connected on a physical breadboard">
</p>

A physical breadboard provides standard connection points into which electronic components can be plugged. Different breadboards may wire those points into different circuits, but a compatible component does not have to be rebuilt for each breadboard.

Snappable applies the same separation to software:

| Breadboard concept | Snappable equivalent |
|---|---|
| Electronic component | Independently compiled software component |
| Standard connection point | Snappable component–runtime contract |
| Electrical signal | RDA container |
| Component lead or pin | Charian `IRda` conversion boundary |
| Wired breadboard | A Snappable-compatible runtime |
| Completed circuit | A component-based application |

The Snappable framework defines the standard component connections. A runtime implements a particular wiring arrangement by loading, configuring, connecting, and driving components.

And just like the breadboard does not decide whether an electronic circuit is valid, Snappable does not decide whether two software components perform compatible functions. Developers still choose appropriate components and design the application circuit.

## Snappable Components: Portability, Composability, and Interchangeability

These terms describe Snappable's properties and advantages that need to be clarified upfront:

| Term | Meaning in Snappable | Provided by Snappable? |
|---|---|---|
| **Runtime-portable** | The same compiled component can run unchanged in different compatible runtimes | Yes — this is a core purpose |
| **Pluggable** | A component can connect to a runtime exposing the compatible Snappable contract | Yes |
| **Composable** | A runtime can connect components into an application data flow | Yes, structurally |
| **Data-compatible** | Connected components understand compatible meanings and representations | Determined by their data contracts |
| **Functionally interchangeable[^1]** | One component can swap with another in the same application role | Only when their functional and data contracts are compatible |

[^1]: It shall be clear that while Snappable defines a standard route of component-to-runtime portability and pluggability, there is **no indication** that arbitrary components would be _functionally_ equivalent or interchangeable. If two components understand compatible RDA data, they can communicate directly. If their representations differ, the application may require a mapping or transformation component. If two components fulfil the same functional and data contracts, an application builder may substitute one for the other without affecting the other components.

<p align="left">
  <img src="img/snappable_breadboard_diagram_2.png" width="700" alt="Two components connecting through the Snappable framework to a runtime that exchanges RDA data">
</p>

There are four elements work together in the Snappable architecture:

| Concept in Snappable | Analogy in breadboard |
|---|---|
|A **Snappable component** contains a focused capability and owns its internal object model. |An IC or an electric component|
|**Charian (`IRda`)** converts between that internal model and a neutral RDA container at the Snappable connection boundary. | Components' input and output are carried as electrical signals |
|The **Snappable framework** defines the common contract through which the compiled component connects to a runtime. | Like a breadboard's pins that any component can be plugged into |
|A **Snappable-compatible runtime** implements that contract, controls component lifecycle and execution, and moves RDA containers through its chosen data-flow structure. | A breadboard implements the standardized pins and wires components into circuits |

Just like ICs and components from different companies can be used in making electrical circuits, Snappable components from different vendors, in their compiled binary form, can be directly used in assembling applications. For example, Component A may use `DataModelX`, while Component B uses `DataModelY`. Neither model has to be compiled into the runtime. Each component performs its own model–to-RDA conversion, and the runtime carries the resulting RDA containers without adopting or interpreting either model.

Charian's `IRda` interface provides the model-conversion mechanism:

```csharp
public interface IRda
{
    void FromRda(Rda rda);  // reconstruct this object's state from an RDA container
    Rda ToRda();             // represent this object's state as an RDA container
}
```

`ToRda()` converts an object's state into an RDA container. `FromRda()` reconstructs the object from an incoming container and reports an error when required values cannot be matched. These methods reflect a pattern, called **self-binding**, that allows the object to resolve its own fields at runtime instead of depending on a compiled schema shared with the host.

The result is separation on two levels:

- **Runtime separation:** the component targets Snappable, not one particular runtime implementation.
- **Model separation:** components with different data models can exchange data via the runtime (which is also independent to the components' domain classes).

## Demo: Portable Components Across Runtimes

Snappable is not merely an architectural proposal. Its API, runtime implementations, and components are functional today.

The following video demonstrates Snappable's central technical value in working software: **compiled Snappable components work in any contract-compatible runtimes, not only on the runtime in which they were originally developed and tested.**

<p align="left">
  <a href="https://www.youtube.com/watch?v=hI04P-XlbHU" target="_blank">
    <img src="https://img.youtube.com/vi/hI04P-XlbHU/maxresdefault.jpg" alt="Watch Snappable components being used without change across runtimes" width="600">
  </a>
</p>

As in the demo, runtimes using Snappable components can be from different vendors and can have different forms - 

The **Snappable Developer Kit** is a reference runtime included in this repository. It serves as a component development tool, providing a visual, one-way pipeline where developers can configure, execute, and test Snappable components.

The **SnapFusion**, [a closed-source runtime from Foldda](https://foldda.com/snapfusion/), can use the same component binaries without them being recompiled, rewritten, or adapted to SnapFusion's domain-object model.

The following demo shows an ETL application can be quickly assembled from pre-built Snappable components, benefiting from their binary compatibility and portability:

<p align="left">
  <a href="https://www.youtube.com/watch?v=l0DjAjVoESo" target="_blank">
    <img src="https://img.youtube.com/vi/l0DjAjVoESo/maxresdefault.jpg" alt="Watch an ETL application being assembled from Snappable components" width="600">
  </a>
</p>

The next demo shows Snappable components' flexibility: they can be configured individually, collaborate through the runtime, and be swapped when another component fulfils a compatible role:

<p align="left">
  <a href="https://www.youtube.com/watch?v=etm8vNLH4po" target="_blank">
    <img src="https://img.youtube.com/vi/etm8vNLH4po/maxresdefault.jpg" alt="Watch Snappable components being configured and interchanged" width="600">
  </a>
</p>

## Who Snappable Is For

Snappable serves three related roles: **component developers** create portable "building block" components, **runtime developers** create the runtime environments that host and connect them, and **application builders** compose working applications by wiring suitable components using a runtime.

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
- **Avoid domain-model coupling:** Exchange RDA containers without adopting or interpreting each component's internal object model.
- **Support varied applications:** Implement anything from a single embedded component plug to a linear pipeline or visual hierarchy.

See **[Implementing the Snappable Runtime API](docs/Implementing-the-Runtime-API.md)** for runtime-hosting guidance and the Component Developer Kit reference implementation.

### Application builders

Use a Snappable-compatible runtime to combine components into an application that meets a technical or business need. The runtime supplies the wiring; the application builder chooses the parts and designs the circuit.

- **Assemble applications faster:** Reuse existing components instead of implementing every capability from scratch.
- **Build at different scales:** Create anything from a single hosted extension to a processing pipeline or a hierarchical SnapFusion application.
- **Adapt the circuit:** Add mappings where data representations differ, or replace a component when another fulfils compatible functional and data contracts.
- **Focus on the outcome:** Concentrate on workflow design and validation while the runtime handles hosting, lifecycle, and data transport.

Snappable makes components structurally pluggable; the application builder remains responsible for choosing components that can work together correctly.

## SnapFusion

**[SnapFusion](https://foldda.com/snapfusion/)** is Foldda's commercial integration/data-processing platform. It provides a visual, hierarchical environment for composing data-processing applications using Snappable components, as well as for real-time monitoring of these applications. [Watch the demos above](#demo-portable-components-across-runtimes) that walk through the process.

<p align="left">
  <img src="img/Foldda-SnapFusion.jpg" width="700" alt="Foldda SnapFusion's GUI interface allows visual real-time monitoring of the hosted integration pipelines.">
</p>

Snappable components from this repo are originally built for SnapFusion. But because they are built on the Snappable API, they can be used in SnapFusion as well as in other Snappable runtimes — in their binary form without recompilation or linking. They are examples of portable, composable, and interchangeable software components across independently developed applications.

While Snappable components can be standardized and shared, applications and runtimes can have different business purposes. For example, the Developer Kit from this repo is a reference runtime and a tool for component development and testing; SnapFusion has a packaged, closed-source layer offering more sophisticated visual control and monitoring, prebuilt solution templates, cut-and-paste deployment, and support — aimed at teams who want the benefits of this component model without building and maintaining the tooling around it themselves. 

## Get Involved

### Build and share components

Create focused components and document their input, output, and functional contracts. Each well-defined component expands the set of applications that can be composed from the available parts.

### Build runtimes

Explore different ways to host and connect the same compiled components: visual designers, embedded pipelines, automated services, specialised tools, or other runtime experiences.

### Improve tests and documentation

Add component, runtime, lifecycle, failure, and cross-runtime portability tests. Additional end-to-end examples will also make the framework easier to evaluate and adopt.

## Contact

Contact the project owner at contact@foldda.com with questions or enquiries.
