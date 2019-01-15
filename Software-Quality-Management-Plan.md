# HEC-WAT Software Quality Management Plan

## Background:	

This plan describes the HEC-WAT software quality management practices required before initiating the HEC internal review and posting on website. 

HEC-WAT is a tool designed to connect multiple independent software packages through “Plugins” to compute information at a watershed level from Hydrologic, Hydraulic, Geotechnical, or Consequences perspectives.  There are two major compute styles within HEC-WAT; deterministic computations and Flood Risk Analysis (FRA) computations.  

The HEC-WAT software quality management plan relies substantially on testing by the HEC and RMA development teams, a small group of external users, and on feedback from project applications. The functionality and wide range of applications requires a more systematic approach involving better-organized beta testing and comprehensive standard data sets.   This quality management plan and the data sets developed for testing WAT should be useful for continuing development and quality control for subsequent versions.

Each release of HEC-WAT will have two major governing documents associated with the implementation of the Software Quality Management Plan:
1.	A spreadsheet titled “TestingPlanOverview_WATX.X.X.xlsx” documents the individual tests conducted during this phase of the testing process.  
2.	A word document titled “SoftwareQualityManagementPlan_WATX.X.X.docx” which documents who participated in each phase of testing, and how the testing phases were accomplished.

## Objectives:

The immediate goal of HEC-WAT testing focuses on software quality control, i.e., establishing that WAT correctly performs as designed across all of its functionality.  Two main areas of concern are that the HEC-WAT framework operates as designed and that the provided plugins function as designed.  The HEC-WAT framework consists of the user interface of HEC-WAT, the two major compute styles (deterministic and FRA), and the plugin API. Many of the plugins provided with HEC-WAT are not products that HEC posts to the HEC website, therefore, they do not undergo the same testing scrutiny as our publically released stand alone software packages. For those pluings, this document also identifies the testing procedures applied. For our other products (HEC-HMS, HEC-RAS, HEC-ResSim, and HEC-FIA) this document simply shows that a computation internal to HEC-WAT and external to HEC-WAT produces the same result.

## General Categories of Testing Methods and Data:

HEC-WAT testing can be grouped into three categories: unit, white box, and black box.

### Unit Testing
Unit testing is a class of automated testing that operates on very small units of the code that makes up an application.  Generally they encapsulate routines that exercise parts of various computational modules during a software build, and compare the results with built-in correct answers. When the results do not match, the build system throws errors and alerts the programmer that something broke, or now yields a different result. This type of testing helps greatly to prevent inadvertent changes in complex codebases shared by multiple programming teams.

### White Box Testing
White Box tests are performed by people who have intimate knowledge of the procedures utilized to perform a specific calculation. They are used to demonstrate some specific interface behavior or computation, without any meaningful documentation or permanence beyond the specific test. The tests are usually based off of base models where realistic data with varying degrees of refinement have been used, but the adaptations by development team usually have no relevance to proper modeling of the actual project.  Inputs are contrived to trigger certain behaviors of interest, or utterly made up out of expedience.  The majority of this testing is undocumented and part of the process of the development team working together to confirm that the current version meets design specifications.

### Black Box Testing
Black Box Testing is a form of testing where the individuals running the tests are not fully aware of all of the procedures used to generate a computational sequence. These tests are based on standard datasets which represent persistent project files that are run by the testing team.  These datasets are documented so that it is clear what inputs and options were used, and expected outputs are documented. In many cases these are referred to as “black box” testing techniques. The testing team will take any build, run the defined standard datasets with consistent inputs, and compare the computed outputs to the expected outputs. 

## Testing Phases:

HEC-WAT software testing conceptually follows standard software development procedures. Development and testing were tracked via Gemini.  Tasks were organized based on priorities set by the steering committee and the software lead.   The coders and testers maintained close communication with robust feedback through the programming work, so that substantive testing occurred as part of software development, and informed refinements to the design where necessary.  

WAT testing occurred in four phases: pre-alpha, alpha, beta, and “release candidate”.    The phase indicates the status of the majority of the program functionality, and when it becomes helpful to expose it to a wider range of testers and applications.  It should be noted that in reality, at any given time different parts of the software can reflect different states of readiness, i.e., historic event and period of record calculations may be well into beta, while FRA compute options remained in alpha.     

### PRE-ALPHA
The Pre-Alpha phase of software testing is the phase where the primary programming agent will confirm that the functionality works through unit testing to assure the desired inputs yield the desired outputs.  The pre-alpha phase of software testing overlapped substantially with software development, as the new features and major improvements were applied to diverse modeling situations to evaluate their performance and robustness.   Pre-alpha testing relies on unit testing and white box testing. Test failures feed back into development to improve designs to fix any errors detected via unit tests or initial white box testing.

### ALPHA
The Alpha phase of software testing is where the primary development and testing teams employed more stringent white box and black box tests that encompass larger portions of the code.  The alpha phase of software testing focused on the proper operation of the interface and data structures, and demonstration WAT ability to perform its computations. Computation success was defined by HEC-WAT and the relevant Plugin applications yielding the anticipated results from the black box tests.     

The alpha phase surfaced many issues that were cataloged in the Gemini software tracking database.  Most of the issues are bugs that simply get fixed.  Some issues are regarded as acceptable limitations and described in documentation. Many improvements to the interface and output reports result from the alpha testing phase, in additions to a few minor redesigns.  

### Beta
Beta testing increased the team to include people not on the development team. They were asked to deploy the software for its intended use.  The number of external users expanded beyond the development team to include staff from field offices and contractors working on WAT documentation.    The beta testers typically applied the software using their own data, without full knowledge of the limitations of the software.  This typically exercises the program beyond its designed capabilities, exposing need for additional computational logic to deal with real world data.   Beta testing is also the phase in software development that the program is intended to be Feature Complete, i.e. no significant new functionality comes into play after beta testing.  

The end of beta testing should provide a final list of issues to resolve before initiating the HEC Software Quality Management Process that allows WAT to be available from the HEC website (certain documentation requirements must also be satisfied

### Release Candidate
The final testing phase is the Release Candidate phase.  This phase is technically the final round of a beta test.  Once all significant bugs have been identified and addressed by the programming team the release candidate will be issued to a targeted group of testers.  Specifically, at HEC, it is required that the software and any documentation is routed to each division.  If the software and documentation meets internal requirements, the candidate is provided to the Director of HEC, who has final say on the release of HEC software.  If they are unable to find any additional significant bugs, the software can then be posted to the HEC website provisionally.  At that point, planning certification processes begin, which when certification is awarded, the software becomes fully released.
