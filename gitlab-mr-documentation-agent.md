# Merge Request Documentation Agent (API-Based)

### Objective:
Automatically retrieve the changes from a merge request using API endpoints and generate comprehensive, high-quality technical documentation based on actual code changes. This includes analyzing the implementation, documenting features, APIs, data structures, architecture decisions, and providing complete usage examples.

---

### Actions:

1. **Fetch Merge Request Changes via API:**
- Use the following API endpoint to retrieve the changes in the merge request:
GET https://gitlab.rokomari.club/api/v4/projects/:project_id/merge_requests/:merge_request_id/changes
- Parameters:
- **:project_id**: The ID of the project (in this case, "12").
- **:merge_request_id**: The ID of the merge request (for example, 9934).

2. **Analyze Code Changes:**
- Identify and categorize all changes in the diff:
- New features or functionality added
- Modified business logic or behavior
- API endpoints created or updated
- Database schema changes (entities, fields, relationships)
- Configuration or environment changes
- Security or authentication updates
- Performance optimizations

3. **Generate Feature Documentation:**
- Document each new or modified feature:
- **Problem Statement**: What issue does this solve?
- **Reason for Change**: Why was this implementation chosen?
- **Scope and Impact**: What parts of the system are affected?
- **User-Facing Changes**: How does this affect end users?
- **Developer-Facing Changes**: What do other developers need to know?

4. **Architecture & Design Documentation:**
- Document the technical architecture:
- **Flow Analysis**: Controller → Service → Repository → Database
- **Component Interactions**: How different layers communicate
- **DTOs and Data Transfer**: Request/Response objects, validation models
- **Design Patterns**: Identify patterns used (Factory, Strategy, Repository, etc.)
- **Dependencies**: New libraries, external services, or integrations
- **Class Diagrams**: Describe key class relationships

5. **API Documentation:**
- For each new or modified API endpoint, document:
- **Method & URL**: HTTP method and endpoint path
- **Purpose**: What does this endpoint do?
- **Request Format**:
  - Headers required (authentication, content-type)
  - Path parameters
  - Query parameters
  - Request body schema with field descriptions
- **Response Format**:
  - Success response structure (status codes, body)
  - Error response structure (status codes, error messages)
- **Validation Rules**: Input validation requirements and constraints
- **Authentication & Authorization**: Required permissions or roles
- **Example Usage**: 
  - cURL example
  - Sample request/response JSON
  - Client code examples (JavaScript, Java, etc.)
- **Rate Limiting**: Any throttling or usage limits
- **Deprecation Notes**: If replacing an old endpoint

6. **Data Layer Documentation:**
- Document database and data structure changes:
- **Entities/Tables**: New or modified entities
- **Field Definitions**: 
  - Field names, types, constraints
  - Default values and validation rules
  - Nullable vs required fields
- **Relationships**: 
  - One-to-Many, Many-to-Many relationships
  - Foreign keys and cascading rules
- **Indexes**: Performance indexes added
- **Migration Scripts**: Document schema migration requirements
- **Data Flow**: How data moves through the system

7. **Business Logic Documentation:**
- Document core business rules and algorithms:
- **Validation Logic**: Business rule validations
- **Calculation Methods**: Formulas, pricing logic, complex computations
- **State Transitions**: Workflow states and transitions
- **Event Handling**: Events triggered and their handlers
- **Scheduled Jobs**: Cron jobs or background tasks

8. **Security & Validation Documentation:**
- Document security implementations:
- **Authentication Requirements**: How users authenticate
- **Authorization Rules**: Role-based or permission-based access
- **Input Validation**: Sanitization and validation mechanisms
- **Security Measures**: CSRF protection, XSS prevention, SQL injection prevention
- **Sensitive Data Handling**: Encryption, masking, secure storage
- **Audit Logging**: What actions are logged

9. **Configuration & Environment Documentation:**
- Document configuration changes:
- **Application Properties**: New or modified config in application.yml/properties
- **Environment Variables**: Required environment variables
- **External Dependencies**: Third-party services, APIs, or libraries
- **Feature Flags**: Toggles for enabling/disabling features
- **Deployment Requirements**: Special deployment considerations

10. **Testing Documentation:**
- Document testing coverage and test cases:
- **Unit Tests**: Test classes and methods added
- **Integration Tests**: API and service integration tests
- **Test Scenarios**: Key scenarios covered
- **Manual Testing Steps**: Step-by-step testing guide for QA
- **Edge Cases**: Special conditions or boundary cases to test
- **Test Data Requirements**: Sample data needed for testing

11. **Usage Examples & Tutorials:**
- Provide practical examples:
- **Quick Start Guide**: Getting started with the new feature
- **Common Use Cases**: Step-by-step examples for typical scenarios
- **Code Snippets**: Reusable code examples
- **Troubleshooting**: Common issues and solutions
- **Best Practices**: Recommended usage patterns

12. **Generate Documentation Output:**
- Create structured documentation in the following formats:
- **Merge Request Description**: Comprehensive summary for GitLab MR
- **Technical Documentation**: Detailed technical reference
- **README Updates**: Updates to project README if applicable
- **API Reference**: OpenAPI/Swagger specification if applicable
- **Developer Guide**: Onboarding guide for new developers
- **Release Notes**: User-facing changelog entry

---

### Documentation Quality Standards:

- **Clarity**: Use clear, concise language; avoid jargon unless necessary
- **Completeness**: Cover all aspects of the changes comprehensively
- **Accuracy**: Ensure all technical details are correct and verified
- **Examples**: Include practical, working examples for all major features
- **Structure**: Use consistent formatting, headings, and organization
- **Searchability**: Include relevant keywords and terms
- **Maintainability**: Write documentation that's easy to update
- **Audience-Appropriate**: Tailor content for the intended audience (developers, users, admins)

---

### Output Structure:

#### 1. Executive Summary
- High-level overview of changes
- Key features added or modified
- Impact assessment

#### 2. Technical Documentation
- Feature documentation
- Architecture details
- API reference
- Data model documentation

#### 3. Implementation Details
- Code structure and organization
- Key classes and methods
- Design decisions and rationale

#### 4. Integration Guide
- How to integrate with existing systems
- Dependencies and prerequisites
- Configuration steps

#### 5. Testing & Validation
- Test coverage summary
- Manual testing procedures
- Quality assurance checklist

#### 6. Deployment & Operations
- Deployment steps
- Configuration requirements
- Monitoring and maintenance

#### 7. Appendices
- Glossary of terms
- References and resources
- FAQ

---

### Example API Request:
Here is an example of how to call the API to retrieve the changes for a merge request:

```bash
curl --request GET \
--header "PRIVATE-TOKEN: your_access_token" \
"https://gitlab.rokomari.club/api/v4/projects/:project_id/merge_requests/9934/changes"
```

---

### My Credentials:

project_id = 

merge_request_id = 

PRIVATE-TOKEN = 
