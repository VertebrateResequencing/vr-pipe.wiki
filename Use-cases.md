This document describe the functional requirements in casual format.

# Run Pipeline

## Main Success Scenario

A user has some data accessible to the nodes of a computing cluster and wishes to analyse it by running a series of analysis tools over it. The user uses the VRPipe system to choose or create a new pipeline, configured as appropriate for the data. The system then automatically runs the pipeline in the background. As it runs the user has the option of monitoring its progress and getting an estimated time of completion. The system sends the user a notice when the pipeline completes. Optionally, the user can query the system about what the pipeline did and where the results are. 

## Alternate Scenarios

If the system detects an error that might be resolvable through repetition, perhaps with parameter changes that will not affect the result, it will automatically attempt to recover from the error without bothering the user.

If one of the steps of the pipeline encounters a non-recoverable error, the user is notified and provided sufficient information that they might be able to resolve the error themselves. A mechanism is provided to the user to either mark the error as resolved (so that the system will retry that step once more), or to force the system to go back one or more steps and try again from there, possibly with alternate parameters provided by the user for use in that particular case only.

If the system detects that steps of the pipeline are not getting scheduled for execution on the compute cluster for a long time, the user is notified.

If the system detects that steps of the pipeline are not actively running when they should be, the system will check to see if they have been deliberately suspended in the third-party distributed resource management system (DRM). If they were and remain so for a long time, or if the DRM cannot be accessed for a long time, the user is notified. If they were not deliberately suspended, or if the user was notified in the previous case and chooses to trigger this behaviour, the system will kill the processes associated with the problematic step(s) and retry them automatically.