# Project Routes
GET    /api/projects                            # Get all projects

GET    /api/projects/:projectId                 # Get single project by ID

GET    /api/projects/:projectId/rewards         # Get rewards for a project

GET    /api/projects/:projectId/backings        # Get backings for a project

POST   /api/projects                            # Create a new project

PUT    /api/projects/:projectId                 # Update a project

DELETE /api/projects/:projectId                 # Delete a project

# Category Routes
GET    /api/categories                          # Get all categories

POST   /api/projects/:projectId/categories      # Add category to a project

DELETE /api/projects/:projectId/categories/:categoryId  # Remove category from a project

# Reward Routes
GET    /api/projects/:projectId/rewards         # (repeat) Get rewards for a project

POST   /api/rewards                             # Create a new reward

PUT    /api/rewards/:rewardId                   # Update a reward

DELETE /api/rewards/:rewardId                   # Delete a reward

# Backing Routes
POST   /api/backings                            # Back a project (create pledge)

# User Details
GET    /api/users/:userId/projects              # Get projects by a specific user

# Auth / Session Routes
POST   /api/session                             # Log in

DELETE /api/session                             # Log out

POST   /api/users                               # Sign up

GET    /api/session                             # Restore user session
