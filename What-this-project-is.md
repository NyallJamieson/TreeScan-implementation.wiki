Welcome to the TreeScan-implementation wiki!

**What this project is:**

This project supports the practical implementation of TreeScan-based syndromic surveillance in public health settings. The goal is to move from a research example to a repeatable, operational workflow that health departments can use to detect unusual patterns in emergency department (ED) data in near–real time.

This wiki documents the technical and operational steps needed to go from raw ED data to TreeScan results. It is designed to support implementation across sites with different data systems, access constraints, and computing environments.

**What TreeScan is:**

TreeScan is a statistical surveillance tool that scans across diagnosis hierarchies and time to identify diagnosis clusters that are unusually elevated, without relying on predefined syndromes.

**What baseline operational readiness means:**

In this documentation, “baseline operational readiness” means that a site can:

Prepare TreeScan input files from its own ED data

Run TreeScan in its own computing environment using standard settings

Generate and view TreeScan outputs (results and temporal graphs)

Repeat this process reliably over time (even if some steps are still manual)

This distinguishes between:

Demo or example runs (e.g., running TreeScan on provided test data), and

Operational use (running the pipeline on real ED data in your own environment)

This wiki focuses on helping sites reach baseline operational readiness. More advanced topics (e.g., full automation, downstream reporting products, and organizational response workflows) are documented in later sections.

Who this wiki is for

This wiki is intended for people who are directly involved in implementing or operating TreeScan, including:

Public health epidemiologists

Informatics and data engineering staff

IT staff supporting secure computing environments

Program staff coordinating surveillance workflows

You do not need to be a TreeScan developer or a statistical methods expert to use this wiki. The documentation focuses on practical implementation, common failure points, and real-world constraints.

Pipeline overview

High-level workflow:

Local ED systems (ESSENCE / EHR / data warehouse)
→ Visit-level analytic dataset
→ Count file (TreeScan input)

Tree file (diagnosis hierarchy)

Parameter file (analysis configuration)
→ TreeScan run
→ Results + temporal graphs
→ Interpretation and triage

This wiki follows this pipeline step by step, including the points where real-world data access, data quality, and computing constraints commonly cause problems.

How to use this wiki

You can read this wiki linearly or jump to the section that matches where you are stuck:

If you are unsure how to extract or structure your ED data → Local Data Sources & Access

If you are building TreeScan input files → Visit-Level Analytic Dataset and Count File Generation

If TreeScan won’t run in your environment → Running TreeScan

If you have results but are unsure how to interpret them → Outputs & Interpretation

If you want to assess your site’s readiness to use TreeScan operationally → Operational Readiness Checklist

Each section includes common failure modes and practical troubleshooting guidance.

Quick start

If you are new to TreeScan implementation:

Review the pipeline overview above to understand the overall workflow.

Run the provided example pipeline end-to-end to confirm TreeScan runs in your environment.

Identify how ED data are accessed at your site (ESSENCE, data warehouse, etc.).

Map your local data to the standard visit-level analytic dataset schema.

Generate a count file from a small sample of real data.

Use the Operational Readiness Checklist to identify remaining gaps.