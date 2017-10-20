# Roles

1. Admin
2. Manager
3. Member

# Major Entities

## User

A user could be a Creator, Assignee, and Subscriber. A user will be having one role (Admin, Manager, Member). 

## Project

## Label

## Item

Tasks & issues are called items. An item could be either in Open state or Closed state.

## Milestone

## Discussion

Discussions are added directly under items

## Comment

Comments are part of a discussion.  These are the replies added under a discussion.

## Navigation

## /

If the user is not logged in, the landing page will contain login and registration forms.
The landing page shows a dashboard for logged in user. They can navigate to other pages from the landing page.

## /projects

List of all projects.

## /{project-name}

Project dashboard.

## /{project-name}/items

List of all items with pagination.

## /{project-name}/{item-num}

Item details.

## /{project-name}/milestones

List of all milestones

## /{project-name}/milestones/{name}

Milestone details.

## /{project-name}/labels

List of all labels.
