# Features List
## What We're Building
This Kickstarter clone project has these features:


**Landing Page**

**Projects**

**Rewards**

**Backings**

**Categories**

**User Auth**

## Features:
### Landing Page
- Homepage that showcases projects/images
- Featured/trending projects display
- Easy to navigate and understand for new users/project owners


### Projects (this is Full CRUD)
- Users can create funding campaigns for their ideas and projects.

**CRUD Implementation for Projects feature:**

Create - Create new projects with title, description, funding goal, timeline, etc

Read - Browse all projects and view detailed project pages

Update - The project creators can edit their project information

Delete - The project creators can delete their projects

**Additional Features:**

Image upload functionality
Category assignment
Real-time funding progress tracking
Countdown timer showing days remaining


### Rewards (this Full CRUD)
Overview: Project creators can offer incentive tiers to encourage backing at different levels.

**CRUD:**

Create - Add new reward tiers to projects

Read - Display all available rewards on project pages

Update - Edit reward details and descriptions

Delete - Delete the reward tiers (only if no one has backed them yet)

**Additional Features:**

- Minimum backing amount requirements
- Reward descriptions and delivery estimates
- Optional quantity limits
- Claimed vs. available tracking


### Backings (Partial CRUD)
Overview: Users can financially support projects and track their contributions.

**CRUD:**

Create - Back projects by selecting rewards and pledging money to the project
Read - View personal backing history and project updates on your backings

**Rules for backers:**

- Users can't back their own projects
- Backing amount must meet reward tier minimums
- One backing per user per project
- Complete backing history accessible to users


### Categories (Partial CRUD)
Overview: Organize and filter projects by type to improve discoverability.

**CRUD:**
Create/Update - Assign categories when creating or editing projects

Read - Browse projects by category and use category filters

Delete - Remove categories from projects, kind of goes along with the Update feature


Category Options for example, we will discuss which ones to use, add, etc:

Technology
Art
Games
Music
Design
Food
Film & Video
Etc.
A discovery tab like kickstarter has??

### User Authentication
The starter template already gives us most of this, but we need to add:

Demo User - We need to add this for testing,demo-ing
Protected Routes - Prevent non-users from creating projects or backing
