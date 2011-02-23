This document describes the functional requirements.

# Use Case UC1: Install VRPipe

* Scope: VRPipe
* Level: user goal
* Primary Actor: Developer
* Success Guarantee: VRPipe system is usable on the compute cluster. Site-wide configuration parameters can be recalled automatically or manually when needed, and are returned as they were defined. Passwords are not visible to those without privileges.

## Stakeholders and Interests

* Developer: Wants an easy way to install the system and to test if installation was successful. Wants the system to be compatible with his hardware/software, or at least needs to be able to easily make it compatible. Wants to be able to define site-wide configuration options such as the database name and password, to save time in redefining these options (that don't change) every time a new pipeline is set up.
* System Administrator: Does not want to do a system-wide installation, or allow root access. Does not want passwords stored insecurely.

## Main Success Scenario

    1. Developer acquires the VRPipe code.
    2. Developer runs the installation script.

    3. System prompts for a site-wide configuration option.
    4. Developer provides the configuration option.
    5. System stores the option on disc for later installation.
    3-5 repeated until all options provided.

    6. System runs a test suit.
    7. System confirms the tests were successful.
    8. System proceeds with installation.
    9. System provides summary of actions and confirmation of installation success.

## Alternative Flows

    2a. System detects missing external dependencies:
        1. System offers to install missing dependencies.
        2. Developer allows this.
        3. Dependencies are installed.
            2a. Developer does not allow this:
                1. System exits in failure.

    3a. These options include:
        1. What distributed resource management systems (DRM) are available?
        2. Which DRM should be used by default?
        3. Which queues in the DRM should be used in order of preference?
        4. What are the limits (memory, time, disc space) for each queue?
        5. What should be the default root directory in which STDOUT and STDERR files will be stored?
        6. What is the global maximum number of jobs to be scheduled per-user across all queues?
        7. Which database systems are available?
        8. Which database should be used by default?
        9. What credentials are needed to read and write to the database?

    4a. System detects an invalid supplied option:
        1. System explains what options are allowed and repeats 3. for the same option.

    6a. One or more tests failed:
        1. System shows which tests failed and exits in failure.

    8a. Installation fails for any reason:
        1. If known, system reports why installation failed, eg. no permission to write files.
        2. System exits in failure.

# Use Case UC2: Run Pipeline

* Scope: VRPipe
* Level: user goal
* Primary Actor: Researcher
* Success Guarantee: .

## Stakeholders and Interests

* Developer: 
* System Administrator: 

## Main Success Scenario

A user has some data accessible to the nodes of a computing cluster and wishes to analyse it by running a series of analysis tools over it. The user uses the VRPipe system to choose or create a new pipeline, configured as appropriate for the data. The system then automatically runs the pipeline in the background. As it runs the user has the option of monitoring its progress and getting an estimated time of completion. The system sends the user a notice when the pipeline completes. Optionally, the user can query the system about what the pipeline did and where the results are. 

## Alternate Scenarios

If the system detects an error that might be resolvable through repetition, perhaps with parameter changes that will not affect the result, it will automatically attempt to recover from the error without bothering the user.

If one of the steps of the pipeline encounters a non-recoverable error, the user is notified and provided sufficient information that they might be able to resolve the error themselves. A mechanism is provided to the user to either mark the error as resolved (so that the system will retry that step once more), or to force the system to go back one or more steps and try again from there, possibly with alternate parameters provided by the user for use in that particular case only.

If the system detects that steps of the pipeline are not getting scheduled for execution on the compute cluster for a long time, the user is notified.

If the system detects that steps of the pipeline are not actively running when they should be, the system will check to see if they have been deliberately suspended in the third-party DRM. If they were and remain so for a long time, or if the DRM cannot be accessed for a long time, the user is notified. If they were not deliberately suspended, or if the user was notified in the previous case and chooses to trigger this behaviour, the system will kill the processes associated with the problematic step(s) and retry them automatically.