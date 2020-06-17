# Backend Routes

## HTML
  * GET / application#fallback_index_html

## API Endpoints

### users
  * POST /api/v1/users - sign up
  * DELETE /api/v1/users/:userId - remove user
  * PATCH /api/v1/users/:userId - edit user

### session
  * GET /api/v1/logged_in - login status
  * POST /api/v1/login - log in
  * DELETE /api/v1/logout - log out

### plants
  * GET /api/v1/users/userId/plants - return user's plants
  * GET /api/v1/plants - return all public plants
  * GET /api/v1/plants/plantId - return plant
  * POST /api/v1/plants - create plant
  * PATCH /api/v1/plants/plantId - edit plant
  * DELETE /api/v1/plants/plantId - remove plant

### images
  * GET /api/v1/images/imageId - return image
  * POST /api/v1/images - create image
  * DELETE /api/v1/images/imageId - remove image
