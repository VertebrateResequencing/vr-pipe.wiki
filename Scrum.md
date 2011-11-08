We will be developing VRPipe using the [Scrum methodology](http://en.wikipedia.org/wiki/Scrum_%28development%29) as far as possible. With so few people, Sendu will have to take the roles of 'Product Owner', 'Scrum Master' and 'team member'.

* Daily scrum meetings will be from 9:45-10am Tuesday to Thursday and 10:30-10:45am Friday, in the office.
* Sprints will last 1 week, with the planning meeting on Mondays 10-11am, and the review and retrospective on Fridays 4-5pm; both in N326
* This means a weekly "release" of VRPipe, which in practical terms means code for the sprint must be locked down early on Friday morning (before the daily scrum) so that the entire test suite can be run prior to a new master being tagged and the code going into production in time for the review at 4pm.

# Backlogs

* [[Product Backlog]]: the prioritised master list of everything that needs to get done
* [[Sprint Backlog]]: what we've agreed to get done this week
* [[Sprint Completions]]: things from the Product Backlog we've completed

# Acceptance Criteria

Typical things to enter the [[Sprint Backlog]] will include pipelines and their component steps. Unless otherwise noted, the acceptance criteria for completing work on these will be:

* Steps must be independent and not make assumptions about their inputs beyond what they define in their StepIODefinitions.
* A test with custom (small) test data must be written, must show that the step/pipeline really works as expected, and must pass all OK.