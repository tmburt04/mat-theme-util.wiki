## Integration

### 1. Install Material Theme Util package

### 2. Import the following stylesheets in

`./styles.scss`

```scss
@import "~@angular/material/theming";
@include mat-core();
@import "~mat-theme-util/theme-util";
```

> No material theme should be imported, defined or set.

### 3. Import the following packages in your AppModule

```javascript
...
import { ThemeUtilModule, ThemeUtilService } from 'mat-theme-util';

@NgModule({
  imports: [
    ...
    ThemeUtilModule
  ],
  providers: [
    ThemeUtilService
  ]
  ...
})
export class AppModule { }
```

### Usage

#### - Theme Initialization

`app.component.ts`

```javascript
...
  primary = "#5F121F";
  accent = "#2F7F89";
  warn = "#ff0000";

  constructor(private themeUtil: ThemeUtilService) {
    this.themeUtil.initTheme(
      this.primary,
      this.accent,
      this.warn
    );
  }
...
```

#### - Setting Palette Colors

`app.component.ts`

```javascript
...
  updatePrimary(hexCode: string) {
    this.themeUtil.setPrimaryPalette(hexCode);
    // this.themeUtil.setAccentPalette(hexCode);
    // this.themeUtil.setWarnPalette(hexCode);
  }
...
```

> This code can be used in any component the **ThemeUtilService** is autowired