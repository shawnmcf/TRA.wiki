# Introduction

Introduction / Overview text goes here.  This page will be structured based on the Architecture Design Standards Document.  The content can be divided into multiple pages if desired. 

# Architecture Representations
High-level expectations of the development and maintenance of architecture representations, or “views”, are provided in the following subsections. Each module vendor will be expected to develop similar representations for each of their modules. Specific documentation and diagramming formats and templates should be elaborated and agreed upon with IDHW prior to the start of architecture development.

## Business Architecture
Business Architecture is a visual representation of IDHW’s business capabilities and organizational structures, and the relationship between these capabilities, business groups, and other stakeholders such as members and providers. Knowledge and definition of the business architecture is a prerequisite to the architecture work outlined in the following sections, as it is key to determining and demonstrating the business value of MMIS modernization activities.

The objectives of capturing Business Architecture are to:

* Develop a high-level vision of the capabilities and business value to be delivered as part of the proposed future state MMIS architecture
* Develop the future state business architecture, describing operations needed to achieve the identified capabilities and business value

The Business Architecture representations should capture the following areas across all MMIS modules:

* Business Areas-Capabilities View: High-level business capabilities and the business areas they are associated with (see sample in Figure 1)
* Business Areas-Information View: Business functionality areas and the high-level business information exchanged between them (Figure 2 demonstrates this view, using the current MMIS solution as an example)

## Module Architecture
Module Architecture is a representation of the MMIS modules, their associated vendors, and how they relate to business areas and capabilities. Knowledge and definition of the module architecture is critical to the management of MMIS modernization, as it is used to determine any gaps and impacts of the intermediate steps of module modernization that may occur during the project. This knowledge will give IDHW the needed information to make effective procurement decisions, as well as the ability to make key architectural decisions during project implementation to accommodate previously unforeseen circumstances.

Current-state and future-state module architecture should be developed, as both will be needed to identify gaps and to manage the implementation of updated modules. Diagrams and artifacts from existing and prospective vendors should be used as inputs to creating the module architecture. Figure 3 below provides an example view of business areas related to modules and vendors. When the System Integrator and new modules join the project, updated/additional view(s) should be created to depict the integration between modules, accounting at a high-level for the types of data exchanged and the frequency with which it is exchanged between modules.

The objectives of capturing current- and future-state Module Architecture are to:
* Describe and demonstrate how the recommended modular architecture enables the business architecture and business capabilities identified in Section 2.1 Business Architecture
* Facilitate analysis of potential intermediate modular architecture states which may occur during modernization
* Identify and document any gaps which may occur in intermediate states during vendor transition(s)

The Module Architecture representations should capture the following areas across all MMIS modules:
* Business Capabilities-Module View: Linkage between modules, their vendors, and the business capabilities identified in Section 2.1 Business Architecture (see sample in Figure 2)
* Module-Integration View: All integrations between modules, accounting at a high level for data types, data standards, and exchange frequencies

## Application Architecture
The Application Architecture design representations of the individual modules will include detailed diagrams of the structure for each module. This will include showing interactions between any applications within the module, including the data exchanged and the business process supported. This will include clearly diagramming how the module (and applications that are components of the module) are organized.

An additional required layer of documentation will be design representations that show how each module will interact with the other modules, the other MMIS components, and the system users.

Application Architecture is essentially “…a structural map of how an organization's software applications are assembled and how those applications interact with each other to meet business or user requirements. An application architecture helps ensure that applications are scalable and reliable, and assists enterprises identify gaps in functionality.”1 This should include describing how the applications interact with other solution components such as an application integration platform.

The objectives of capturing Application Architecture are to:
* Develop the future-state MMIS application architecture, capturing the flow of interactions within and across each MMIS module
* Identify and document gaps between prospective MMIS module capabilities and the needed functionality identified in Section 2.1 and Section 2.2



## Information Architecture

The purpose of Information Architecture is, as described by ARMA International as “…the art and science of making information usable, findable, manageable, and securable. This is accomplished by applying information science to enterprise information environments to model and design logical systems for organizing, labeling, navigating, and searching information.” 2 Gartner describes it similarly, as “…activities that define a company’s business information assets, as well as the assets’ sources, structure, classification, and associations. Information architecture enables understanding and utilizing enterprise data and analytic assets to achieve desired business outcomes.” 

Capturing information architecture at the level of detail required by IDHW, across all modules comprising the MMIS solution, is key to integrating various “systems of record” into a cohesive MMIS solution. Utilizing good data lineage practices (e.g., understanding where and how data is stored, which software and systems have access to that data, and how the data is used) is essential to the effective integration and management of modules.

The DMSF provides information architecture approaches in relation to the management of IDHW data assets. Modular vendors should be informed by and in compliance with the DMSF during the entire MMIS modernization project lifecycle.

The objectives of capturing Information Architecture are to:
* Develop the future-state MMIS information architecture, capturing the high-level flow of information contained within each MMIS module
* Identify and document gaps between prospective MMIS module capabilities and the needed functionality identified in Section 2.1 and Section 2.2
* The Information Architecture representations should capture the following areas across all MMIS modules:
* Information View: A explanation of how the data in the solution is classified and structured, as well as a high-level view of the structure

## Technical Architecture

## Security Architecture

# Architecture Goals and Constraints

## Compliance Goals and Constraints

## Design and Implementation Constraints

## Capacity and Performance Requirements

# Software Development Life Cycle Standards

## Integration Standards and Practices

## Modular Development Minimum Standards

## User Experience and User Interface Standards




