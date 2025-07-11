# Redux State Shape

## What We Need
We need Redux to store data for all our frontend routes. Here's what we came up with based on our routes:

`javascript{
  session: { user: {} },
  projects: { allProjects: {}, userProjects: {}, currentProject: {} },
  rewards: { byProject: {}, currentRewards: {} },
  backings: { userBackings: {}, currentBacking: {} },
  categories: { allCategories: {}, projectCategories: {} },
  ui: { loading: {}, errors: {}, forms: {} }
}`

## Session
For LoginForm/SignupForm pages
`javascriptsession: {
  user: { id: 1, username: "john", email: "john@email.com" } || null
}`

## Projects

For HomePage, ProjectIndex, ProjectShow, ProjectForm, UsersProjects

`javascriptprojects: {
  // HomePage & ProjectIndex
  allProjects: { 
    1: { id: 1, title: "My Project", goal_amount: "1000", current_amount: "500" }
  },
  // UsersProjects 
  userProjects: { 1: {}, 2: {} },
  // ProjectShow
  currentProject: { id: 1, title: "My Project", /* full details */ }
}`

## Rewards
For RewardList, RewardForm pages
`javascriptrewards: {
  // RewardList page
  byProject: {
    1: { 
      5: { id: 5, title: "Reward 1", minimum_amount: "50", project_id: 1 }
    }
  },
  // RewardForm page
  currentRewards: { 5: { id: 5, title: "Reward 1" } }
}`

## Backings
For BackProjectForm, UserBackings pages
`javascriptbackings: {
  // UserBackings page
  userBackings: {
    10: { id: 10, amount: "50", project: {}, reward: {} }
  },
  // BackProjectForm page
  currentBacking: { project_id: 1, reward_id: 5, amount: "50" }
}`

## Categories
For ProjectIndex filtering, ProjectCategoriesForm page
`javascriptcategories: {
  // All categories for filtering
  allCategories: {
    1: { id: 1, name: "Technology" },
    2: { id: 2, name: "Art" }
  },
  // ProjectCategoriesForm page
  projectCategories: {
    1: [1, 2]  // project 1 has categories 1 and 2
  }
}`

## UI

For loading states, form data, errors

`javascriptui: {
  loading: { 
    projects: false, 
    rewards: false, 
    backings: false,
    categories: false 
  },
  errors: { 
    projects: null, 
    rewards: null,
    backings: null,
    session: null 
  },
  forms: {
    projectForm: { title: "", description: "" },
    backingForm: { amount: "", reward_id: null },
    rewardForm: { title: "", minimum_amount: "" }
  }
}`


Store Setup

`javascriptexport const store = configureStore({
  reducer: {
    session: sessionReducer,
    projects: projectsReducer, 
    rewards: rewardsReducer,
    backings: backingsReducer,
    categories: categoriesReducer,
    ui: uiReducer
  }
});`