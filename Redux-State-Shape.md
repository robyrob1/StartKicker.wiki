# Redux State Shape

## Basic Structure for our redux state

```javascript
{
  session: {},
  projects: {},
  rewards: {},
  backings: {},
  categories: {},
  ui: {}
}
```

## Session
Current user info

```javascript
session: {
  user: { id: 1, username: "john" } || null
  user: { id: 2, username: "tim" } || null

}
```

## Projects
All projects, user projects, current project

```javascript
projects: {
  allProjects: {},
  userProjects: {},
  currentProject: {}
}
```

## Rewards
Rewards organized by project

```javascript
rewards: {
  byProject: {}
}
```

## Backings
User's backing history

```javascript
backings: {
  userBackings: {}
}
```

## Categories
Project categories

```javascript
categories: {
  allCategories: {}
}
```

## UI
Loading states, errors, form data

```javascript
ui: {
  loading: {},
  errors: {},
  forms: {}
}
```

## Notes
- Keep it simple for now
- Add more stuff as we need it
- Store things by ID
