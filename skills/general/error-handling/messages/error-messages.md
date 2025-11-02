# Error Messages Catalog

User-friendly error messages for CompileForge.

---

## Authentication & Authorization

```typescript
export const AUTH_ERRORS = {
  // Login
  INVALID_CREDENTIALS: 'Invalid email or password',
  ACCOUNT_LOCKED: 'Your account has been locked. Please contact support',
  EMAIL_NOT_VERIFIED: 'Please verify your email address to continue',

  // Registration
  EMAIL_EXISTS: 'An account with this email already exists',
  WEAK_PASSWORD: 'Password must be at least 8 characters with uppercase, lowercase, and numbers',
  PASSWORDS_DONT_MATCH: 'Passwords do not match',

  // Session
  SESSION_EXPIRED: 'Your session has expired. Please log in again',
  TOKEN_INVALID: 'Invalid authentication token',

  // Permissions
  UNAUTHORIZED: 'You must be logged in to perform this action',
  FORBIDDEN: 'You do not have permission to perform this action',
  INSTRUCTOR_ONLY: 'Only instructors can perform this action',
  STUDENT_ONLY: 'Only students can perform this action',
  ADMIN_ONLY: 'Only administrators can perform this action'
};
```

---

## Courses

```typescript
export const COURSE_ERRORS = {
  // Not found
  NOT_FOUND: 'Course not found',
  DELETED: 'This course has been deleted',
  ARCHIVED: 'This course has been archived',

  // Status
  NOT_PUBLISHED: 'This course is not yet published',
  NO_LONGER_AVAILABLE: 'This course is no longer available',

  // Enrollment
  ENROLLMENT_FULL: 'This course is full',
  ENROLLMENT_CLOSED: 'Enrollment for this course is closed',
  ALREADY_ENROLLED: 'You are already enrolled in this course',
  NOT_ENROLLED: 'You are not enrolled in this course',
  PREREQUISITES_NOT_MET: 'You do not meet the prerequisites for this course',

  // Access
  ACCESS_DENIED: 'You do not have access to this course',
  NOT_INSTRUCTOR: 'Only the course instructor can perform this action',

  // Modification
  CANNOT_DELETE_ACTIVE: 'Cannot delete course with active enrollments',
  CANNOT_MODIFY_PUBLISHED: 'Cannot modify published course content',

  // Validation
  TITLE_REQUIRED: 'Course title is required',
  TITLE_TOO_SHORT: 'Course title must be at least 3 characters',
  DESCRIPTION_REQUIRED: 'Course description is required',
  CATEGORY_INVALID: 'Invalid course category',
  DATES_INVALID: 'End date must be after start date'
};
```

---

## Assignments

```typescript
export const ASSIGNMENT_ERRORS = {
  // Not found
  NOT_FOUND: 'Assignment not found',
  DELETED: 'This assignment has been deleted',

  // Status
  NOT_PUBLISHED: 'This assignment is not yet published',
  CLOSED: 'This assignment is no longer accepting submissions',

  // Submission
  LATE: 'This assignment is past the due date',
  ALREADY_SUBMITTED: 'You have already submitted this assignment',
  NOT_SUBMITTED: 'No submission found for this assignment',

  // Files
  FILE_REQUIRED: 'Please upload a file',
  FILE_TOO_LARGE: 'File size exceeds maximum allowed (10MB)',
  FILE_TYPE_INVALID: 'Invalid file type. Allowed types: PDF, DOCX, ZIP',
  NO_FILES_UPLOADED: 'No files were uploaded',

  // Grading
  ALREADY_GRADED: 'This submission has already been graded',
  GRADE_INVALID: 'Grade must be between 0 and 100',
  FEEDBACK_REQUIRED: 'Feedback is required when assigning a grade',

  // Access
  NOT_YOUR_SUBMISSION: 'You can only view your own submissions',
  NOT_COURSE_INSTRUCTOR: 'Only the course instructor can grade submissions',

  // Validation
  TITLE_REQUIRED: 'Assignment title is required',
  DESCRIPTION_REQUIRED: 'Assignment description is required',
  DUE_DATE_REQUIRED: 'Due date is required',
  DUE_DATE_PAST: 'Due date must be in the future',
  POINTS_INVALID: 'Points must be a positive number'
};
```

---

## Submissions

```typescript
export const SUBMISSION_ERRORS = {
  // Not found
  NOT_FOUND: 'Submission not found',

  // Status
  CANNOT_MODIFY_GRADED: 'Cannot modify a graded submission',
  CANNOT_RESUBMIT: 'Resubmissions are not allowed for this assignment',

  // Files
  FILE_UPLOAD_FAILED: 'Failed to upload file. Please try again',
  FILE_CORRUPT: 'The uploaded file appears to be corrupted',
  FILE_VIRUS: 'File failed security scan',

  // Content
  CONTENT_EMPTY: 'Submission content cannot be empty',
  CONTENT_TOO_LONG: 'Submission content exceeds maximum length',

  // Plagiarism
  PLAGIARISM_DETECTED: 'Potential plagiarism detected in this submission',
  SIMILARITY_HIGH: 'This submission has high similarity to other submissions'
};
```

---

## User Profile

```typescript
export const PROFILE_ERRORS = {
  // Not found
  NOT_FOUND: 'User profile not found',

  // Update
  NAME_REQUIRED: 'Name is required',
  NAME_TOO_SHORT: 'Name must be at least 2 characters',
  BIO_TOO_LONG: 'Bio must not exceed 500 characters',

  // Avatar
  AVATAR_TOO_LARGE: 'Avatar image must be less than 2MB',
  AVATAR_INVALID_TYPE: 'Avatar must be a JPG, PNG, or GIF image',
  AVATAR_UPLOAD_FAILED: 'Failed to upload avatar. Please try again',

  // Email
  EMAIL_REQUIRED: 'Email is required',
  EMAIL_INVALID: 'Invalid email address',
  EMAIL_TAKEN: 'This email is already in use',

  // Password
  PASSWORD_INCORRECT: 'Current password is incorrect',
  PASSWORD_TOO_SHORT: 'Password must be at least 8 characters',
  PASSWORD_WEAK: 'Password must contain uppercase, lowercase, and numbers'
};
```

---

## Network & System

```typescript
export const SYSTEM_ERRORS = {
  // Network
  NETWORK_ERROR: 'Network error. Please check your internet connection',
  TIMEOUT: 'Request timed out. Please try again',
  CONNECTION_LOST: 'Connection lost. Reconnecting...',

  // Server
  SERVER_ERROR: 'Server error. Please try again later',
  SERVICE_UNAVAILABLE: 'Service temporarily unavailable',
  MAINTENANCE: 'System is under maintenance. Please check back soon',

  // Rate limiting
  TOO_MANY_REQUESTS: 'Too many requests. Please try again later',
  RATE_LIMIT_EXCEEDED: 'Rate limit exceeded. Try again in {seconds} seconds',

  // Generic
  UNKNOWN_ERROR: 'An unexpected error occurred. Please try again',
  OPERATION_FAILED: 'Operation failed. Please try again',

  // Database
  DATABASE_ERROR: 'Database error occurred',
  DATA_INTEGRITY_ERROR: 'Data integrity error',

  // Validation
  VALIDATION_FAILED: 'Validation failed. Please check your input',
  INVALID_INPUT: 'Invalid input provided',
  MISSING_REQUIRED_FIELDS: 'Please fill in all required fields',

  // Not found
  RESOURCE_NOT_FOUND: 'The requested resource was not found',
  PAGE_NOT_FOUND: 'Page not found',

  // Conflict
  RESOURCE_EXISTS: 'Resource already exists',
  DUPLICATE_ENTRY: 'Duplicate entry found'
};
```

---

## File Upload

```typescript
export const FILE_ERRORS = {
  TOO_LARGE: 'File size exceeds maximum allowed ({maxSize}MB)',
  INVALID_TYPE: 'Invalid file type. Allowed types: {allowedTypes}',
  UPLOAD_FAILED: 'Failed to upload file. Please try again',
  NO_FILE_SELECTED: 'Please select a file to upload',
  MULTIPLE_NOT_ALLOWED: 'Only one file can be uploaded',
  TOO_MANY_FILES: 'Too many files. Maximum allowed: {maxFiles}',
  FILE_NAME_INVALID: 'Invalid file name. Please use only letters, numbers, and hyphens',
  FILE_EXISTS: 'A file with this name already exists',
  VIRUS_DETECTED: 'File failed security scan'
};
```

---

## Validation Messages

```typescript
export const VALIDATION_ERRORS = {
  REQUIRED: '{field} is required',
  TOO_SHORT: '{field} must be at least {min} characters',
  TOO_LONG: '{field} must not exceed {max} characters',
  INVALID_FORMAT: 'Invalid {field} format',
  INVALID_EMAIL: 'Invalid email address',
  INVALID_URL: 'Invalid URL format',
  INVALID_DATE: 'Invalid date format',
  DATE_IN_PAST: '{field} must be in the future',
  DATE_IN_FUTURE: '{field} must be in the past',
  MIN_VALUE: '{field} must be at least {min}',
  MAX_VALUE: '{field} must not exceed {max}',
  MUST_BE_NUMBER: '{field} must be a number',
  MUST_BE_INTEGER: '{field} must be an integer',
  MUST_BE_POSITIVE: '{field} must be a positive number',
  INVALID_ENUM: 'Invalid value for {field}. Allowed values: {allowed}'
};
```

---

## Success Messages

```typescript
export const SUCCESS_MESSAGES = {
  // Course
  COURSE_CREATED: 'Course created successfully',
  COURSE_UPDATED: 'Course updated successfully',
  COURSE_DELETED: 'Course deleted successfully',
  COURSE_PUBLISHED: 'Course published successfully',

  // Enrollment
  ENROLLED_SUCCESS: 'Successfully enrolled in course',
  UNENROLLED_SUCCESS: 'Successfully unenrolled from course',

  // Assignment
  ASSIGNMENT_CREATED: 'Assignment created successfully',
  ASSIGNMENT_UPDATED: 'Assignment updated successfully',
  ASSIGNMENT_DELETED: 'Assignment deleted successfully',
  ASSIGNMENT_PUBLISHED: 'Assignment published successfully',

  // Submission
  SUBMISSION_CREATED: 'Assignment submitted successfully',
  SUBMISSION_UPDATED: 'Submission updated successfully',
  SUBMISSION_GRADED: 'Submission graded successfully',

  // Profile
  PROFILE_UPDATED: 'Profile updated successfully',
  AVATAR_UPDATED: 'Avatar updated successfully',
  PASSWORD_CHANGED: 'Password changed successfully',
  EMAIL_VERIFIED: 'Email verified successfully',

  // Auth
  LOGIN_SUCCESS: 'Logged in successfully',
  LOGOUT_SUCCESS: 'Logged out successfully',
  REGISTRATION_SUCCESS: 'Registration successful. Please verify your email',
  PASSWORD_RESET_SENT: 'Password reset link sent to your email',
  PASSWORD_RESET_SUCCESS: 'Password reset successfully',

  // File
  FILE_UPLOADED: 'File uploaded successfully',
  FILE_DELETED: 'File deleted successfully'
};
```

---

## Helper Functions

```typescript
// apps/frontend/src/app/core/utils/error-messages.ts
export function getErrorMessage(error: any): string {
  // HTTP error with message
  if (error?.error?.message) {
    return error.error.message;
  }

  // HTTP error with errors object
  if (error?.error?.errors) {
    const errors = Object.values(error.error.errors);
    return errors.join(', ');
  }

  // Status code fallbacks
  if (error?.status) {
    switch (error.status) {
      case 0:
        return SYSTEM_ERRORS.NETWORK_ERROR;
      case 400:
        return SYSTEM_ERRORS.INVALID_INPUT;
      case 401:
        return AUTH_ERRORS.UNAUTHORIZED;
      case 403:
        return AUTH_ERRORS.FORBIDDEN;
      case 404:
        return SYSTEM_ERRORS.RESOURCE_NOT_FOUND;
      case 422:
        return SYSTEM_ERRORS.VALIDATION_FAILED;
      case 429:
        return SYSTEM_ERRORS.TOO_MANY_REQUESTS;
      case 500:
        return SYSTEM_ERRORS.SERVER_ERROR;
      case 503:
        return SYSTEM_ERRORS.SERVICE_UNAVAILABLE;
      default:
        return SYSTEM_ERRORS.UNKNOWN_ERROR;
    }
  }

  // Error object with message
  if (error?.message) {
    return error.message;
  }

  // Fallback
  return SYSTEM_ERRORS.UNKNOWN_ERROR;
}

// Format validation error with placeholders
export function formatValidationError(
  template: string,
  params: Record<string, any>
): string {
  return template.replace(/\{(\w+)\}/g, (match, key) => {
    return params[key]?.toString() || match;
  });
}

// Example usage
const error = formatValidationError(VALIDATION_ERRORS.TOO_SHORT, {
  field: 'Title',
  min: 3
});
// Result: "Title must be at least 3 characters"
```

---

## Key Takeaways

✅ Never expose technical details to users
✅ Use clear, actionable error messages
✅ Provide context about what went wrong
✅ Suggest how to fix the error
✅ Use consistent formatting
✅ Include field names in validation errors
✅ Provide success messages for positive feedback
