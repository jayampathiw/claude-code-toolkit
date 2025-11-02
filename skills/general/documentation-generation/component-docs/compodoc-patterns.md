# Compodoc Configuration Patterns

Compodoc setup for generating Angular component documentation.

---

## Configuration

```json
// .compodocrc.json
{
  "tsconfig": "apps/frontend/tsconfig.app.json",
  "output": "docs/compodoc",
  "theme": "material",
  "name": "CompileForge Frontend",
  "language": "en-US",
  "includes": "apps/frontend/src/**/*.md",
  "includesName": "Guides",
  "customFavicon": "apps/frontend/src/favicon.ico",
  "customLogo": "apps/frontend/src/assets/logo.png",
  "coverageTest": 80,
  "coverageMinimumPerFile": 70,
  "disablePrivate": true,
  "disableInternal": true,
  "disableGraph": false,
  "disableCoverage": false,
  "disableRoutesGraph": false,
  "serve": true,
  "port": 8081,
  "watch": true
}
```

---

## Scripts

```json
{
  "scripts": {
    "compodoc": "compodoc -p apps/frontend/tsconfig.app.json",
    "compodoc:serve": "compodoc -p apps/frontend/tsconfig.app.json -s",
    "compodoc:watch": "compodoc -p apps/frontend/tsconfig.app.json -s -w",
    "compodoc:coverage": "compodoc -p apps/frontend/tsconfig.app.json --coverageTest 80"
  }
}
```

---

## Component Documentation

```typescript
/**
 * Course list component with search and filtering.
 *
 * @component
 * @example
 * <app-course-list
 *   [searchTerm]="searchTerm"
 *   (courseSelected)="onCourseSelected($event)">
 * </app-course-list>
 */
@Component({
  selector: 'app-course-list',
  standalone: true,
  template: `...`
})
export class CourseListComponent {
  /**
   * Search term for filtering.
   * @input
   */
  @Input() searchTerm = '';

  /**
   * Emitted when course is selected.
   * @output
   */
  @Output() courseSelected = new EventEmitter<Course>();
}
```

---

## Key Features

- Component documentation
- Dependency graphs
- Route documentation
- Coverage reports
- Search functionality
- Theming options
