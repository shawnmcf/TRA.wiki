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

Technical Architecture representations of the modules will clearly diagram the technology components and layout of each MMIS module, as well as any integration technologies or tools determined necessary to facilitate the secure exchange of information between modules.

The objectives of capturing Technical Architecture are to:
* Develop the future state MMIS technical architecture, capturing technology components including hosting, infrastructure, and security components
* Identify and document gaps between prospective MMIS module capabilities and the needed application and information capabilities

The Technical Architecture representations should capture the following areas across all MMIS modules:
* Technology View: Hosting and infrastructure specifications within modules and between modules
   * Hosting platform(s)
   * Network interconnections and tunnels
   * Middleware, COTS, and GOTS products required for integration

The Technical Maturation Vision and Roadmap deliverable will provide additional guidance on the technical architecture and strategy.

## Security Architecture

Security Architecture representations of the security components of each MMIS module will be required for each module. These representations will provide context and clarify on the proposed security design for each module. As with Application and Information Architecture, some module-specific information may be considered vendor proprietary. IDHW, however, will have the right to view key details about a vendor’s technical and security architecture to evaluate and mitigate performance and security concerns. Examples include where and how module’s software is hosted, as well as necessary integration details such as mutually agreed upon secure interfaces or network tunnels used to exchange information between modules.

The objectives of capturing Security Architecture are to:
* Develop the future state MMIS security architecture, including hosting, infrastructure, and security components
* Identify and document gaps between prospective MMIS module capabilities and the needed application and information capabilities 

The Security Architecture representations should capture the following areas across all MMIS modules:
* Security View: Location and data flow for security components, including encryption information
   * Identity and Access Management components, such as authorization services and user directories
   * Security Incident and Event Monitoring (SIEM) services
   * Log collection and monitoring

# Architecture Goals and Constraints

This section describes the high-level goals and constraints which have significant impact on the MMIS future state architecture. These areas are key inputs to the implementation of modernized MMIS modules and supporting tools and should be considered and accommodated as part of MMIS modernization to ensure successful implementation and integration of modules.

## Compliance Goals and Constraints

The objectives of capturing compliance goals and constraints are to:
* Ensure the future state MMIS solution is always in compliance with current, relevant IDHW, State, and Federal policies
* Ensure security and privacy requirements are continually met across all modules, as well as necessary performance measures, audit requirements, and internal controls

Table 4 provides a sample of the compliance standards and requirements areas that should be considered as part of the future system architecture development described in Section 2.



## Design and Implementation Constraints

The objectives of capturing design and implementation constraints are to:
* Ensure the future state MMIS solution, and intermediate transition states of the MMIS solution, can integrate with existing IDHW and partner systems
* Ensure continued operation of MMIS solution during intermediate transition states to the future MMIS solution architecture

The following design and implementation constraints should be considered as part of the future state architecture development described in Section 2:
* Contract timeframes: Throughout the project, it will be critical for the joint project teams (PMO, IDHW, SI, and module vendors) to be aware of the contract timeframes for the legacy components and implications of that to implementation timing of each module

## Capacity and Performance Requirements

# Software Development Life Cycle Standards

## Integration Standards and Practices

## Modular Development Minimum Standards

## User Experience and User Interface Standards




