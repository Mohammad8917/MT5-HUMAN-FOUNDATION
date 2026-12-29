# Third-Party Components, Provenance and License Register

**Status:** Initial register — source license captured; no third-party code or dependency has been approved or copied.  
**Repository:** `Mohammad8917/MT5-HUMAN-FOUNDATION`  
**Register owner:** Project governance; see product notebook section 16.6.  
**Last verified:** 2026-12-29

## 1. Mandatory rules

1. This file is the single central register for third-party provenance, license decisions, obligations and dependency records. Do not duplicate this information across implementation or test files.
2. Do not add project-created provenance metadata, source-repository URLs, upstream commit identifiers, license summaries, attribution blocks or copied-source notes to ordinary implementation files or test files.
3. Do not copy upstream license/provenance information into test code, test names, fixtures, snapshots, comments or test documentation. Tests must verify behavior, not carry provenance records.
4. This no-duplication rule does **not** waive a notice, copyright statement, license text, attribution, source-offer, relinking or other condition that the applicable license legally requires in a distributed artifact or in a particular source file. If such a condition applies to a copied/adapted component, record the exact required placement and implement only that required notice in the legally appropriate location. Do not add blanket notices to unrelated files.
5. A repository-level license declaration is not proof that every file, generated artifact, submodule or dependency has the same license. Check the exact selected paths and their complete dependency closure before approval.
6. A source license copied into this register is evidence and a compliance reference; it does not itself approve copying code, installing a dependency, or distributing a derivative/combined work.
7. No component may be used in the product or its build/distribution unless its record is `APPROVED` or `APPROVED_WITH_OBLIGATIONS` and every applicable obligation has been implemented and verified.
8. Missing evidence, unclear ownership, incompatible terms or an unreviewed dependency means `REVIEW_REQUIRED`; do not infer permission from public availability.

## 2. Status definitions

- `APPROVED`: exact component, version, paths and dependency closure reviewed; no outstanding obligations beyond routine record retention.
- `APPROVED_WITH_OBLIGATIONS`: use is permitted only within the recorded scope and after all listed obligations are implemented and verified.
- `REVIEW_REQUIRED`: evidence or legal/technical review is incomplete; use is not permitted.
- `INCOMPATIBLE`: terms or technical constraints conflict with the product's approved distribution or architecture.
- `REJECTED`: the component is not to be used.

## 3. Source register

### 3.1 NautilusTrader — repository-level license evidence

| Field | Recorded value |
|---|---|
| Component / source | NautilusTrader (repository-level license evidence only) |
| Repository | https://github.com/nautechsystems/nautilus_trader |
| Source ref inspected | `develop` |
| Exact source commit inspected | `5972a4229e8fe4f0db8a4334172ff487b19e6f24` |
| License file | `LICENSE` |
| License file blob SHA-1 | `5550e2db15f239ea8d3cf54bfa3b035eab8d3174` |
| Declared license identifier | `LGPL-3.0-only` |
| License text | GNU Lesser General Public License, Version 3, 29 June 2007 |
| Capture date | 2026-12-29 |
| Intended method | License evidence copied verbatim into this central register; no source code copied |
| Selected source-code paths | None approved at this stage |
| Dependencies / transitive dependencies | Not assessed; no dependency approved |
| File-specific notices and copyright | Must be checked individually for each future candidate path |
| Distribution obligations | Not yet assessed for a selected component or product packaging model; LGPL obligations must be reviewed before any use/distribution |
| Current decision | `REVIEW_REQUIRED` |
| Reason | This is only repository-level license evidence. Candidate files, copyright notices, dependency closure, exact use model and distribution obligations have not been fully reviewed. |

**Important scope limitation:** This entry records the license declared by the inspected NautilusTrader repository and the exact root `LICENSE` file at the commit above. It is not a blanket license clearance for every path in that repository.

**Candidate RSI / ATR / EMA code and tests:** no files are approved by this entry. Each exact implementation file, corresponding test file, copyright notice, license applicability and dependency closure requires a separate component record before any copy/adaptation.

## 4. Captured upstream license text

The following text is copied verbatim from NautilusTrader's root `LICENSE` file at the source commit recorded above. It is preserved as source evidence; do not edit the license text.

```text
                   GNU LESSER GENERAL PUBLIC LICENSE
                       Version 3, 29 June 2007

 Copyright (C) 2007 Free Software Foundation, Inc. <https://fsf.org/>
 Everyone is permitted to copy and distribute verbatim copies
 of this license document, but changing it is not allowed.

  This version of the GNU Lesser General Public License incorporates
the terms and conditions of version 3 of the GNU General Public
License, supplemented by the additional permissions listed below.

  0. Additional Definitions.

  As used herein, "this License" refers to version 3 of the GNU Lesser
General Public License, and the "GNU GPL" refers to version 3 of the GNU
General Public License.

  "The Library" refers to a covered work governed by this License,
other than an Application or a Combined Work as defined below.

  An "Application" is any work that makes use of an interface provided
by the Library, but which is not otherwise based on the Library.
Defining a subclass of a class defined by the Library is deemed a mode
of using an interface provided by the Library.

  A "Combined Work" is a work produced by combining or linking an
Application with the Library.  The particular version of the Library
with which the Combined Work was made is also called the "Linked
Version".

  The "Minimal Corresponding Source" for a Combined Work means the
Corresponding Source for the Combined Work, excluding any source code
for portions of the Combined Work that, considered in isolation, are
based on the Application, and not on the Linked Version.

  The "Corresponding Application Code" for a Combined Work means the
object code and/or source code for the Application, including any data
and utility programs needed for reproducing the Combined Work from the
Application, but excluding the System Libraries of the Combined Work.

  1. Exception to Section 3 of the GNU GPL.

  You may convey a covered work under sections 3 and 4 of this License
without being bound by section 3 of the GNU GPL.

  2. Conveying Modified Versions.

  If you modify a copy of the Library, and, in your modifications, a
facility refers to a function or data to be supplied by an Application
that uses the facility (other than as an argument passed when the
facility is invoked), then you may convey a copy of the modified
version:

   a) under this License, provided that you make a good faith effort to
   ensure that, in the event an Application does not supply the
   function or data, the facility still operates, and performs
   whatever part of its purpose remains meaningful, or

   b) under the GNU GPL, with none of the additional permissions of
   this License applicable to that copy.

  3. Object Code Incorporating Material from Library Header Files.

  The object code form of an Application may incorporate material from
a header file that is part of the Library.  You may convey such object
code under terms of your choice, provided that, if the incorporated
material is not limited to numerical parameters, data structure
layouts and accessors, or small macros, inline functions and templates
(ten or fewer lines in length), you do both of the following:

   a) Give prominent notice with each copy of the object code that the
   Library is used in it and that the Library and its use are
   covered by this License.

   b) Accompany the object code with a copy of the GNU GPL and this license
   document.

  4. Combined Works.

  You may convey a Combined Work under terms of your choice that,
taken together, effectively do not restrict modification of the
portions of the Library contained in the Combined Work and reverse
engineering for debugging such modifications, if you also do each of
the following:

   a) Give prominent notice with each copy of the Combined Work that
   the Library is used in it and that the Library and its use are
   covered by this License.

   b) Accompany the Combined Work with a copy of the GNU GPL and this license
   document.

   c) For a Combined Work that displays copyright notices during
   execution, include the copyright notice for the Library among
   these notices, as well as a reference directing the user to the
   copies of the GNU GPL and this license document.

   d) Do one of the following:

       0) Convey the Minimal Corresponding Source under the terms of this
       License, and the Corresponding Application Code in a form
       suitable for, and under terms that permit, the user to
       recombine or relink the Application with a modified version of
       the Linked Version to produce a modified Combined Work, in the
       manner specified by section 6 of the GNU GPL for conveying
       Corresponding Source.

       1) Use a suitable shared library mechanism for linking with the
       Library.  A suitable mechanism is one that (a) uses at run time
       a copy of the Library already present on the user's computer
       system, and (b) will operate properly with a modified version
       of the Library that is interface-compatible with the Linked
       Version.

   e) Provide Installation Information, but only if you would otherwise
   be required to provide such information under section 6 of the
   GNU GPL, and only to the extent that such information is
   necessary to install and execute a modified version of the
   Combined Work produced by recombining or relinking the
   Application with a modified version of the Linked Version. (If
   you use option 4d0, the Installation Information must accompany
   the Minimal Corresponding Source and Corresponding Application
   Code. If you use option 4d1, you must provide the Installation
   Information in the manner specified by section 6 of the GNU GPL
   for conveying Corresponding Source.)

  5. Combined Libraries.

  You may place library facilities that are a work based on the
Library side by side in a single library together with other library
facilities that are not Applications and are not covered by this
License, and convey such a combined library under terms of your
choice, if you do both of the following:

   a) Accompany the combined library with a copy of the same work based
   on the Library, uncombined with any other library facilities,
   conveyed under the terms of this License.

   b) Give prominent notice with the combined library that part of it
   is a work based on the Library, and explaining where to find the
   accompanying uncombined form of the same work.

  6. Revised Versions of the GNU Lesser General Public License.

  The Free Software Foundation may publish revised and/or new versions
of the GNU Lesser General Public License from time to time. Such new
versions will be similar in spirit to the present version, but may
differ in detail to address new problems or concerns.

  Each version is given a distinguishing version number. If the
Library as you received it specifies that a certain numbered version
of the GNU Lesser General Public License "or any later version"
applies to it, you have the option of following the terms and
conditions either of that published version or of any later version
published by the Free Software Foundation. If the Library as you
received it does not specify a version number of the GNU Lesser
General Public License, you may choose any version of the GNU Lesser
General Public License ever published by the Free Software Foundation.

  If the Library as you received it specifies that a proxy can decide
whether future versions of the GNU Lesser General Public License shall
apply, that proxy's public statement of acceptance of any version is
permanent authorization for you to choose that version for the
Library.

```

## 5. Per-component review template

Create one record per independently selected component or inseparable component group. Do not use a repository-wide approval as a substitute.

| Field | Required evidence |
|---|---|
| Component name and type | Exact library, file, test, tool, asset or other component |
| Copyright holder / author | Exact notice in the selected file or authoritative source |
| Source repository and URL | Canonical upstream location |
| Version / tag / immutable commit | Exact immutable revision |
| Selected paths | Exact source and test paths; blob SHA for each |
| Retrieval and review date | Dates and reviewer |
| Use method and scope | COPY / ADAPT / dependency / reference-only / rejected |
| Local modifications | Exact summary and patch reference |
| License identifier and version | SPDX identifier where verified; preserve original notice |
| File-level license evidence | Header, sidecar, exception, or other applicable terms |
| Dependency closure | Direct and transitive dependencies, versions, licenses and notices |
| Obligations | Copyright, attribution, LICENSE/NOTICE, source availability, relinking, installation information and distribution conditions, as applicable |
| Required notice placement | Exact artifact/file/location required by the license; no blanket duplication |
| Overlap assessment | Existing owner and responsibility in the product notebook |
| Independent destination tests | Commands, environment, assertions, coverage and mutation evidence |
| Decision and rationale | One of the defined statuses, with reviewer and date |

## 6. Change-control rule

Update this register before introducing any third-party code, dependency, tool, asset or copied/adapted test into the repository or its build/distribution. Keep implementation and test files free of duplicated provenance records, except for notices that the applicable license specifically requires. Re-check the register before release and whenever a component, version, dependency, license or distribution model changes.
