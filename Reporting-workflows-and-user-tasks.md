This page moved to the wiki of the cockpit's SPI for Java:
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks).

The SPI, `io.vanillabp.businesscockpit:spi-for-java`, lives in a repository of its own,
[business-cockpit-spi-for-java](https://github.com/vanillabp/business-cockpit-spi-for-java), and its
wiki explains everything it holds. The Maven coordinates did not change. The headings below stay so
that older links still land somewhere, and each one leads to its section over there.

1. [Describing one user task](#describing-one-user-task)
1. [Describing a business case](#describing-a-business-case)
1. [The reason somebody cancelled a case](#the-reason-somebody-cancelled-a-case)
1. [Business data in a list column](#business-data-in-a-list-column)
1. [Organizing user tasks](#organizing-user-tasks)
1. [Who caused it: the initiator](#who-caused-it-the-initiator)
1. [Reporting a change from your own code](#reporting-a-change-from-your-own-code)
1. [Reading back what was reported](#reading-back-what-was-reported)
1. [Who may see a workflow module](#who-may-see-a-workflow-module)

## Describing one user task

`@UserTaskDetailsProvider`, which task a method belongs to and in which order methods are chosen:
[Describing one user task](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#describing-one-user-task).

### Which versions of your model a method serves

The `version` attribute:
[Which versions of your model a method serves](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#which-versions-of-your-model-a-method-serves).

### What the method may ask for

The parameters a details provider may declare:
[What the method may ask for](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#what-the-method-may-ask-for).

### The aggregate is there to be read

Why VanillaBP does not save the aggregate after a details provider:
[The aggregate is there to be read](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#the-aggregate-is-there-to-be-read).

## Describing a business case

`@WorkflowDetailsProvider` and who may open a case:
[Describing a business case](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#describing-a-business-case).

## The reason somebody cancelled a case

The comment of a deleted process instance:
[The reason somebody cancelled a case](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#the-reason-somebody-cancelled-a-case).

## Business data in a list column

The `details` map and the full-text search:
[Business data in a list column](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#business-data-in-a-list-column).

## Organizing user tasks

Assignee, candidates, admitted users, dates and notifications:
[Organizing user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#organizing-user-tasks).

## Who caused it: the initiator

The initiator and the key `initiator-source`:
[Who caused it: the initiator](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#who-caused-it-the-initiator).

## Reporting a change from your own code

`BusinessCockpitService.aggregateChanged`:
[Reporting a change from your own code](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#reporting-a-change-from-your-own-code).

## Reading back what was reported

`BusinessCockpitService.getUserTask`:
[Reading back what was reported](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#reading-back-what-was-reported).

## Who may see a workflow module

`WorkflowModuleDetailsProvider` and `WorkflowModuleGroupHierarchy` have a page of their own in the
SPI's wiki:
[Who may see a workflow module](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Who-may-see-a-workflow-module).
What the cockpit does with them is in
[Who sees which workflow module](Security#who-sees-which-workflow-module).
