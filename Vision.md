This document describes the high-level goals and constraints, the business case, and provides an executive summary.

# Introduction

We envision a new "pipeline" system, "VRPipe", for the managed and automated execution of sequences of arbitrary software against massive datasets across large compute clusters. The system would have the flexibility to support varying dataset types, software collections, clusters, types of user (both within and external to the Sanger Institute), and be both robust and efficient.

# Positioning

## Business Opportunity

Existing pipeline systems are not designed with the particular constraints imposed by massive datasets and "high-performance" file-systems in mind, resulting, for instance, in a lack of deeply integrated file integrity checking and other paranoia-based features. None have both command line and web front-ends, allowing both automated systems and casual users easy access to configure, start and monitor pipelines. Only one claims to easily integrate with many third-party systems, but it does so in a way that presents significant compatibility problems. None are able to consider all running pipelines and make the most efficient use of resources at the global level. Ease of use and ease of extension to meet our own specific needs make existing pipeline systems unsatisfactory, creating a need for a new system that rectifies all of these issues.

## Problem Statement

Current pipeline systems suffer from a range of problems, including but not limited to one or more of: inflexibility in pipeline construction and automation; poor fault handling; non-portability; inflexibility in input data specification and handling; limitations on or lack of status reporting; lack of system for reproducing pipelines. These problems lead to an inability to reliably initiate a pipeline and see it through to completion in a timely manner, affecting investigators, project groups and entire scientific communities.

## Product Position Statement

This system is primarily aimed at the bioinformatic community, specifically those working with large datasets such as next-generation sequencing. Its outstanding features include its comprehensive built-in fault handling and recovery systems, its efficient use of compute resources, the flexibility it affords in defining new pipelines, and its portability and ease of use by any bioinformatition.

## Alternatives and Competition

### [[Galaxy|http://galaxy.psu.edu/]]

* Good web-based front-end, makes it easy for end-users to build their own pipelines from collections of pre-made tools. Given a saved pipeline it is also easy to alter parameters. These features make it easy to setup and alter pipelines. This core strength of Galaxy would be duplicated in VRPipe.
* Normally runs tools on local machine, but can take advantage of compute clusters. None-the-less, suffers potential performance and scaling issues thanks to a single python process handling all job management.
* Virtual machine setup that can be used on Amazon Cloud. Has a 1TB data storage limit for user uploads; no way of manually adding more data. Max of 20 nodes?
* Error handling and status reporting limited.
* Written in Python, not designed for programmatic extension at all levels.

### [[eHive|http://www.ensembl.org/info/docs/eHive/index.html]]

* Potentially highly scalable system of workers (though not necessarily resulting in the most efficient usage of compute resources). This core strength of not being limited by a single process would be duplicated in VRPipe.
* Command-line only.
* Error handling and status reporting limited.
* Written in modular Perl with potential for programmatic extension at all levels, though limited API documentation.

# Stakeholder Descriptions

## Stakeholder Summary

sdf

## User Summary

sdf

## Key High-Level Goals and Problems of the Stakeholders

sdf

## User-Level Goals

# Product Overview

## Product Perspective

sdf

## Summary of Benefits

sdf

# Summary of System Features

sdf

# Other Requirements and Constraints

Including design constraints, usability, reliability, performance, supportability, documentation and so forth: see the [[Supplementary Specification]] and the [[Use Cases]].