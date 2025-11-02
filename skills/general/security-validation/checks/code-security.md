# Code Security Checks

## 1. SQL Injection Prevention

### Detection
```regex
# String concatenation in SQL
(query|sql).*=.*`.*\$\{.*\}`
(query|sql).*=.*'.*\+.*'
(query|sql).*=.*".*\+.*"
```

### Examples
```typescript
// ❌ CRITICAL - SQL Injection vulnerability
async getUserByEmail(email: string) {
  const query = `SELECT * FROM users WHERE email = '${email}'`;
  return this.db.query(query);
}

async searchCourses(term: string) {
  return this.db.query(
    "SELECT * FROM courses WHERE title LIKE '%" + term + "%'"
  );
}

// ✅ CORRECT - Parameterized queries
async getUserByEmail(email: string) {
  return this.db.query(
    'SELECT * FROM users WHERE email = $1',
    [email]
  );
}

// ✅ CORRECT - Supabase client (built-in protection)
async searchCourses(term: string) {
  return supabase
    .from('courses')
    .select('*')
    .ilike('title', `%${term}%`);
}

// ✅ CORRECT - Query builder
async getCoursesByDepartment(deptId: string) {
  return this.queryBuilder
    .select('*')
    .from('courses')
    .where('department_id', '=', deptId)
    .execute();
}
```

---

## 2. XSS Protection

### Detection
```regex
# Unsafe innerHTML usage
\[innerHTML\][^>]*=
\.innerHTML\s*=
dangerouslySetInnerHTML
```

### Examples
```typescript
// ❌ CRITICAL - XSS vulnerability
@Component({
  template: `
    <div [innerHTML]="userContent"></div>
  `
})
export class UnsafeComponent {
  userContent = this.getUserInput(); // Dangerous!
}

// ❌ CRITICAL - Direct DOM manipulation
element.innerHTML = userInput;

// ✅ CORRECT - DOMPurify sanitization
import DOMPurify from 'isomorphic-dompurify';

@Component({
  template: `
    <div [innerHTML]="sanitizedContent"></div>
  `
})
export class SafeComponent {
  private readonly rawContent = this.getUserInput();
  public readonly sanitizedContent = DOMPurify.sanitize(this.rawContent);
}

// ✅ BETTER - Text interpolation (auto-escaped)
@Component({
  template: `
    <div>{{ userContent }}</div>
  `
})
export class SafestComponent {
  userContent = this.getUserInput(); // Automatically escaped
}
```

---

## 3. CSRF Protection

### Detection
```regex
# POST/PUT/DELETE without CSRF guard
@(Post|Put|Delete|Patch)\(
```

### Examples
```typescript
// ❌ HIGH - Missing CSRF protection
@Controller('api/users')
export class UserController {
  @Post()
  createUser(@Body() data: CreateUserDto) {
    return this.userService.create(data);
  }

  @Delete(':id')
  deleteUser(@Param('id') id: string) {
    return this.userService.delete(id);
  }
}

// ✅ CORRECT - CSRF protection enabled
import { CsrfGuard } from '@nestjs/common';

@Controller('api/users')
@UseGuards(CsrfGuard) // Protects all endpoints
export class UserController {
  @Post()
  createUser(@Body() data: CreateUserDto) {
    return this.userService.create(data);
  }
}

// ✅ CORRECT - Per-endpoint protection
@Controller('api/admin')
export class AdminController {
  @Post('critical-action')
  @UseGuards(CsrfGuard) // Protect specific endpoint
  criticalAction(@Body() data: any) {
    return this.service.performAction(data);
  }
}
```

---

## 4. Input Validation

### Detection
```regex
# Endpoints without validation
@(Post|Put|Patch)\([^\)]*\)[^{]*\@Body\(\)\s*(data:\s*any|[^:])
```

### Examples
```typescript
// ❌ HIGH - No input validation
@Post('create-course')
createCourse(@Body() data: any) {
  return this.courseService.create(data); // Accepts anything!
}

// ❌ HIGH - Basic DTO without runtime validation
interface CreateCourseDto {
  title: string;
  credits: number;
}

@Post('create-course')
createCourse(@Body() data: CreateCourseDto) {
  return this.courseService.create(data); // Type-only, not validated!
}

// ✅ CORRECT - Zod schema validation
import { z } from 'zod';

const CreateCourseSchema = z.object({
  title: z.string().min(3).max(100),
  description: z.string().max(1000),
  credits: z.number().int().min(1).max(10),
  departmentId: z.string().uuid(),
  syllabusUrl: z.string().url().optional(),
});

type CreateCourseDto = z.infer<typeof CreateCourseSchema>;

@Post('create-course')
createCourse(@Body() data: unknown) {
  const validated = CreateCourseSchema.parse(data); // Throws if invalid
  return this.courseService.create(validated);
}

// ✅ CORRECT - Class-validator (NestJS native)
import { IsString, IsInt, Min, Max, IsUUID, IsUrl, IsOptional } from 'class-validator';

export class CreateCourseDto {
  @IsString()
  @Length(3, 100)
  title: string;

  @IsString()
  @MaxLength(1000)
  description: string;

  @IsInt()
  @Min(1)
  @Max(10)
  credits: number;

  @IsUUID()
  departmentId: string;

  @IsUrl()
  @IsOptional()
  syllabusUrl?: string;
}
```

---

## 5. Authentication & Authorization

### Detection
```regex
# Controllers without guards
@Controller.*\n(?!.*@UseGuards)
```

### Examples
```typescript
// ❌ CRITICAL - No authentication
@Controller('api/grades')
export class GradesController {
  @Get(':studentId')
  getStudentGrades(@Param('studentId') id: string) {
    return this.gradesService.findByStudent(id); // Anyone can access!
  }
}

// ❌ CRITICAL - Admin endpoint unprotected
@Controller('api/admin')
export class AdminController {
  @Get('users')
  getAllUsers() {
    return this.userService.findAll(); // No admin check!
  }
}

// ✅ CORRECT - Authentication required
import { JwtAuthGuard } from '@/guards';

@Controller('api/grades')
@UseGuards(JwtAuthGuard)
export class GradesController {
  @Get(':studentId')
  getStudentGrades(@Param('studentId') id: string) {
    return this.gradesService.findByStudent(id);
  }
}

// ✅ CORRECT - Authentication + Authorization
import { JwtAuthGuard, RolesGuard } from '@/guards';
import { Roles } from '@/decorators';

@Controller('api/admin')
@UseGuards(JwtAuthGuard, RolesGuard)
export class AdminController {
  @Get('users')
  @Roles('admin', 'super_admin')
  getAllUsers() {
    return this.userService.findAll();
  }

  @Delete('user/:id')
  @Roles('super_admin') // Only super admins
  deleteUser(@Param('id') id: string) {
    return this.userService.delete(id);
  }
}

// ✅ CORRECT - Resource-based authorization
@Controller('api/courses')
@UseGuards(JwtAuthGuard)
export class CoursesController {
  @Put(':id')
  @UseGuards(CourseOwnerGuard) // Checks if user owns the course
  updateCourse(
    @Param('id') id: string,
    @Body() data: UpdateCourseDto
  ) {
    return this.courseService.update(id, data);
  }
}
```

---

## 6. Sensitive Data Exposure

### Detection
```regex
# Logging sensitive data
console\.(log|info|debug).*password
console\.(log|info|debug).*token
console\.(log|info|debug).*secret
logger\.(log|info|debug).*password
```

### Examples
```typescript
// ❌ HIGH - Logging sensitive data
async login(credentials: LoginDto) {
  console.log('Login attempt:', credentials); // Exposes password!
  const user = await this.authService.validateUser(credentials);
  const token = await this.authService.generateToken(user);
  console.log('Generated token:', token); // Exposes JWT!
  return { token };
}

// ✅ CORRECT - Safe logging
async login(credentials: LoginDto) {
  this.logger.log(`Login attempt for user: ${credentials.email}`);
  const user = await this.authService.validateUser(credentials);
  const token = await this.authService.generateToken(user);
  this.logger.log(`Token generated for user: ${user.id}`);
  return { token };
}

// ❌ HIGH - Returning sensitive data
@Get('user/:id')
async getUser(@Param('id') id: string) {
  return this.userService.findById(id); // Returns password hash!
}

// ✅ CORRECT - Exclude sensitive fields
@Get('user/:id')
async getUser(@Param('id') id: string) {
  const user = await this.userService.findById(id);
  const { passwordHash, ...safeUser } = user;
  return safeUser;
}

// ✅ BETTER - Use DTOs
@Get('user/:id')
async getUser(@Param('id') id: string): Promise<UserResponseDto> {
  return this.userService.findByIdSafe(id); // Returns DTO without sensitive fields
}
```

---

## 7. File Upload Security

### Detection
```regex
# File upload without validation
@Post.*upload
```

### Examples
```typescript
// ❌ CRITICAL - No file validation
@Post('upload')
@UseInterceptors(FileInterceptor('file'))
uploadFile(@UploadedFile() file: Express.Multer.File) {
  return this.fileService.save(file); // Accepts any file!
}

// ✅ CORRECT - File validation
import { FileValidator } from '@/validators';

@Post('upload')
@UseInterceptors(FileInterceptor('file'))
uploadFile(@UploadedFile() file: Express.Multer.File) {
  // Validate file type
  const allowedTypes = ['image/jpeg', 'image/png', 'application/pdf'];
  if (!allowedTypes.includes(file.mimetype)) {
    throw new BadRequestException('Invalid file type');
  }

  // Validate file size (5MB max)
  const maxSize = 5 * 1024 * 1024;
  if (file.size > maxSize) {
    throw new BadRequestException('File too large');
  }

  // Sanitize filename
  const safeFilename = file.originalname.replace(/[^a-zA-Z0-9.-]/g, '_');

  return this.fileService.save({
    ...file,
    filename: safeFilename
  });
}
```

---

## 8. Command Injection

### Detection
```regex
# Unsafe shell execution
exec\(.*\$\{
spawn\(.*\$\{
child_process
```

### Examples
```typescript
// ❌ CRITICAL - Command injection
import { exec } from 'child_process';

async convertFile(filename: string) {
  exec(`convert ${filename} output.png`); // Dangerous!
}

// ✅ CORRECT - Parameterized execution
import { spawn } from 'child_process';

async convertFile(filename: string) {
  // Validate filename first
  if (!/^[a-zA-Z0-9._-]+$/.test(filename)) {
    throw new Error('Invalid filename');
  }

  // Use spawn with separate arguments
  const child = spawn('convert', [filename, 'output.png']);

  return new Promise((resolve, reject) => {
    child.on('exit', code => {
      if (code === 0) resolve(true);
      else reject(new Error('Conversion failed'));
    });
  });
}
```

---

## 9. Regex Denial of Service (ReDoS)

### Detection
```regex
# Potentially dangerous regex patterns
\(.*\*.*\+
\(.*\+.*\*
```

### Examples
```typescript
// ❌ HIGH - ReDoS vulnerable
const emailRegex = /^([a-zA-Z0-9_\.-]+)@([\da-zA-Z\.-]+)\.([a-zA-Z\.]{2,6})$/;
const malicious = 'a@' + 'a'.repeat(50000) + '.';
emailRegex.test(malicious); // Hangs!

// ✅ CORRECT - Use tested library
import { z } from 'zod';

const emailSchema = z.string().email();
emailSchema.safeParse(email); // Safe validation
```

---

## 10. Session Security

### Detection
```regex
# Insecure session configuration
secure:\s*false
httpOnly:\s*false
sameSite:\s*['"]none['"]
```

### Examples
```typescript
// ❌ CRITICAL - Insecure session
app.use(session({
  secret: 'my-secret',
  cookie: {
    secure: false, // Not HTTPS only
    httpOnly: false, // Accessible via JavaScript
    sameSite: 'none' // CSRF vulnerable
  }
}));

// ✅ CORRECT - Secure session
app.use(session({
  secret: process.env.SESSION_SECRET,
  cookie: {
    secure: true, // HTTPS only
    httpOnly: true, // Not accessible via JavaScript
    sameSite: 'strict', // CSRF protection
    maxAge: 3600000 // 1 hour
  }
}));
```

---

**Last Updated**: 2025-11-01
**Severity**: CRITICAL-HIGH
**Related**: secret-detection.md, architecture.md
