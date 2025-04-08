### Backend API Test Using REST Client (ApiTest.http)
The project includes an `ApiTest.http` file in the backend directory for testing API endpoints directly in VS Code:

1. Location: `/backend/ApiTest.http`
2. Requirements: VS Code with REST Client extension (already included in dev container)
3. Features:
   - Environment variables for different configurations
   - Sample requests for all API endpoints
   - JSON request bodies included
   - Response testing

### How to Use ApiTest.http
1. Open `ApiTest.http` in VS Code
2. Click "Send Request" above any request to test it
3. View response in the split panel
4. Use environment variables for different setups (dev/prod)

### Available Test Endpoints
- `GET /` - Test server connection
- `GET /recipes` - List all recipes
- `POST /recipes` - Create new recipe
- `GET /recipes/:id` - Get specific recipe
- `PUT /recipes/:id` - Update recipe
- `DELETE /recipes/:id` - Delete recipe


## Frontend Testing with Prism Mock Server

### Prism Mock Server
The project comes with a pre-configured Prism mock server for frontend development and testing:

1. Configuration:
   - Automatically starts with dev container
   - Port: 4010
   - OpenAPI spec location: `/doc/openapi.yaml`
   - No additional setup required

### How to Use Prism Mock Server
Make API request `http://localhost:4010`


### Example Usage Scenarios
1. Frontend development without backend
2. Component testing with mock data
3. Error handling testing
4. Loading state testing
5. Integration testing

### Available Mock Endpoints
All endpoints defined in `openapi.yaml` are automatically mocked:
- `GET /recipes` - Returns mock recipe list
- `POST /recipes` - Simulates recipe creation
- `GET /recipes/:id` - Returns mock recipe details
- And all other endpoints defined in the spec