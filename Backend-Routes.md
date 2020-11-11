# Backend Routes

## HTML
* ```GET /``` ```StaticPagesController#root```

## API Endpoints
### ```users```
* ```GET /api/users``` - returns the user information of logged in user
* ```POST /api/users``` - sign up

### ```session```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

### ```packs```
* ```GET /api/packs``` - returns relevant packs (filtered by ```params```)

### ```meditations```
* ```GET /api/meditations/:id``` - returns meditation

### ```user_packs```
* ```GET /api/user_packs/:id``` - returns a logged in user's packs
* ```POST /api/packs/:pack_id/user_packs``` - adds a pack to user's packs
* ```DELETE /api/user_packs/:id``` - removes a pack from a user's packs

### ```meditation_completions```
* ```GET /api/meditation_completions/:id``` - returns a logged in user's completed meditations
* ```POST /api/meditation_completions/:id``` - adds a meditation to a user's completed mediations