# Roles

1. Admin
2. Manager
3. Member

# Major Entities

## User

A user could be a Creator, Assignee, and Subscriber. A user should have one role (Admin, Manager, Member). 

## Project

## Milestone

## Label

## Item

Tasks & issues are called items. An item could be either in Open state or Closed state.

## Discussion

Discussions are added directly under items

## Comment

Comments are part of a discussion.  These are the replies added under a discussion.

## Navigation

## /

If the user is not logged in, the landing page will contain login and registration forms.
The landing page shows recent items and common navigation bar.

## /projects

List of all projects.

## /projects/{project-name}

Project dashboard.

## /items

Items' search results. Search can be performed from anywhere, but this will be search results page.

## /items/{item-num}

Item details.

## /{project-name}/milestones

List of all milestones

## /{project-name}/milestones/{name}

Milestone details.

## /{project-name}/labels

List of all labels.

# Search

Search perform full text search across item title, item description, discussions, and comments. Search also supports filter other fields like assignee, labels, milestones etc. Ordering can be performed by three ways: best match, recently updated, and least recently updated.

Supported fields: project, label, milestone, author, editor, created, updated, assignee, subscriber, subscribers, state, discussions, comments, mention, discussion_author, discussion_editor, discussion_created, discussion_updated, comment_author, comment_editor, comment_created, comment_updated

Space between field operations and/or text entry is treated as `AND`. The second and third example are equal.

Examples:

```
hello world
hello world label:priority
hello world AND label:priority
hello world OR label:priority
hello world NOT label:priority
```

Fields supporting `>` & `<` operators: created, updated, discussions, comments, subscribers, discussion_created, discussion_updated, comment_created, comment_updated

Example:

```
hello world discussions:>6
hello world created:>2017-01-05
```

Fields supporting range (`..`) operator: discussions, comments, subscribers

Example:

```
hello world discussions:3..7
```

Fields can be repeated.

Example:

```
hello world label:priority/1 label:bug
```

Operations on fields can be grouped using brackets.

Example:

```
hello world (label:priority/1 label:bug OR label:feature) AND (discussions:>4 comments:>5)
```
