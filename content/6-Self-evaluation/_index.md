---
title: "Self-Assessment"
date: 2026-12-22
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During the internship from 17 October to 30 December 2026, I joined the First Cloud AI Journey program and worked on GamePulse, a data platform for the PC game market. My part was the Admin Dashboard, serverless analytics, permissions and cost control. This page looks back at what I did, what I learned and what I still need to work on.

I rated myself on three levels: Good, Fair and Average. The evidence comes from my work in this report.

| No. | Criterion | Rating | Evidence |
| --- | --- | --- | --- |
| 1 | Professional knowledge and skills | Fair | Built the Admin Dashboard: database, API and Vue interface |
| 2 | Ability to learn | Good | Learned Glue and Athena, then ran queries on the project data |
| 3 | Proactiveness | Fair | Most of the building was done in the last two weeks |
| 4 | Sense of responsibility | Good | Wrote 25 integration tests and checked the result on production, read-only |
| 5 | Discipline | Fair | Followed the plan, but the work was not spread evenly |
| 6 | Communication | Fair | Wrote the workshop and blog posts to explain my part |
| 7 | Teamwork | Fair | Took my own part of the project and worked on the shared system |
| 8 | Problem solving | Fair | Limited the admin service's database permissions so a code bug cannot change game data |
| 9 | Contribution to the project | Good | Admin Dashboard, serverless analytics and the permission and cost documents |
| 10 | Overall | Fair | Finished the main parts; some AWS steps are still proposals |

## What I did

- **Admin Dashboard:** I designed and built it with its own login, an audit log and three roles. A Viewer can only look, an Operator can do daily tasks and an Admin has the management rights. It has a database schema, an API, a command line tool for accounts and a Vue interface.
- **Serverless analytics:** I exported a snapshot of 1,000 games to CSV, put it in Amazon S3, described it in the Glue Data Catalog and queried it with Athena, without creating another database server.
- **Documents:** I wrote the workshop on IAM permissions, analytics, AWS Budgets and clean-up, and three blog posts about the problems I worked on.

## What I learned

**About permissions.** Each user and service should have only what it needs. The admin service has its own database user that can write to one schema only, so a mistake in the code cannot change the game data. I also learned that hiding a button in the browser is not security; the server has to check the role.

**About data analytics.** Athena can query a file in S3 directly, which suits a small dataset. I had to skip the header line and convert text columns to numbers in the query. The cost depends on the data scanned, so file size and query habits matter.

**About working style.** A report should separate what has been verified from what is only proposed. It is better to write "not done yet" than to let readers think something is running.

## Strengths

- I check my work before calling it finished, for example with integration tests and read-only checks on production.
- I write down the limits of what I built, so others know what they can rely on.

## Areas to improve

- **Time management:** I should start building earlier instead of leaving most of it to the last two weeks.
- **Teamwork:** I should share progress more often and ask for feedback while I am still working.
- **Hands-on practice:** I need to run the AWS console steps of the workshop myself and record the results.
- **Testing and security:** the retry flow still needs an end-to-end test on production, and the admin login has no multi-factor authentication.

## Next steps

In the coming time, I want to create the Athena workgroup and budgets that are still proposals, add multi-factor authentication to the admin login and keep studying IAM and the AWS data services.
