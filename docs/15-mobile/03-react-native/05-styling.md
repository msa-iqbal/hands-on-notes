# React Native Styling

Styling is an essential part of React Native development. It controls how application components look, how they are arranged, and how they adapt to different screen sizes and operating systems.

React Native provides a styling system inspired by CSS, but it uses JavaScript objects instead of traditional CSS stylesheets.

Developers can use styles to define:

* Layout and positioning.
* Dimensions and spacing.
* Colors and backgrounds.
* Typography.
* Borders and shadows.
* Flexbox arrangements.
* Responsive interfaces.
* Platform-specific appearance.

Understanding React Native styling is important for building consistent, accessible, responsive, and maintainable mobile applications.

# 🗁 Understanding the React Native Styling System

React Native styles are JavaScript objects containing style properties and values.

Unlike web CSS, React Native does not use traditional CSS files, selectors, or cascading rules.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

function WelcomeScreen() {
  return (
    <View
      style={{
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
        backgroundColor: '#f3f4f6'
      }}
    >
      <Text
        style={{
          fontSize: 24,
          fontWeight: 'bold',
          color: '#1f2937'
        }}
      >
        Welcome to React Native
      </Text>
    </View>
  );
}

export default WelcomeScreen;
```

**Styling architecture:**

```mermaid
flowchart TD
    A["React Native Component"] --> B["Style Definition"]
    B --> C["Style Object"]
    C --> D["React Native Renderer"]
    D --> E["Native Platform Styling"]
    E --> F["Rendered Interface"]
```

# 🗁 Ways to Apply Styles

React Native supports several ways to apply styles to components.

**Inline styles**

Inline styles are defined directly inside the component's `style` property.

```tsx
import React from 'react';

import {
  View,
  Text
} from 'react-native';

function InlineStyleExample() {
  return (
    <View
      style={{
        padding: 20,
        backgroundColor: '#dbeafe'
      }}
    >
      <Text
        style={{
          fontSize: 20,
          color: '#1e40af'
        }}
      >
        Inline Styling
      </Text>
    </View>
  );
}

export default InlineStyleExample;
```

Inline styles are useful for simple or dynamic styling, but excessive use can make components difficult to maintain.

**StyleSheet API**

The `StyleSheet` API provides a structured way to define reusable style objects.

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function StyleSheetExample() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>
        StyleSheet Example
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#f3f4f6'
  },

  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#111827'
  }
});

export default StyleSheetExample;
```

**Style arrays**

A component can receive multiple style objects through an array.

Later styles override earlier styles when the same property is defined.

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function StyleArrayExample() {
  return (
    <View style={[styles.box, styles.rounded]}>
      <Text style={[styles.text, styles.highlight]}>
        Combined Styles
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  box: {
    padding: 20,
    backgroundColor: '#e5e7eb'
  },

  rounded: {
    borderRadius: 12
  },

  text: {
    fontSize: 16,
    color: '#111827'
  },

  highlight: {
    fontWeight: 'bold',
    color: '#2563eb'
  }
});

export default StyleArrayExample;
```

**Conditional styles**

Styles can be selected dynamically according to component state or props.

```tsx
import React, { useState } from 'react';

import {
  View,
  Text,
  Pressable,
  StyleSheet
} from 'react-native';

function ConditionalStyleExample() {
  const [active, setActive] = useState(false);

  return (
    <View style={styles.container}>
      <Pressable
        onPress={() => setActive(value => !value)}
        style={[
          styles.button,
          active && styles.activeButton
        ]}
      >
        <Text style={styles.text}>
          {active ? 'Active' : 'Inactive'}
        </Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20
  },

  button: {
    padding: 14,
    backgroundColor: '#6b7280',
    borderRadius: 8
  },

  activeButton: {
    backgroundColor: '#16a34a'
  },

  text: {
    color: '#ffffff',
    textAlign: 'center'
  }
});

export default ConditionalStyleExample;
```

# 🗁 StyleSheet API

`StyleSheet` is a React Native API for creating and organizing style definitions.

Its `create()` method provides a structured way to define styles outside component rendering.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function ProfileCard() {
  return (
    <View style={styles.card}>
      <Text style={styles.name}>
        Muhammad
      </Text>

      <Text style={styles.role}>
        Software Engineer
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 20,
    margin: 16,
    backgroundColor: '#ffffff',
    borderRadius: 12,
    elevation: 3
  },

  name: {
    fontSize: 22,
    fontWeight: 'bold'
  },

  role: {
    fontSize: 14,
    color: '#6b7280',
    marginTop: 6
  }
});

export default ProfileCard;
```

**Benefits of StyleSheet:**

* Organizes styles separately from component markup.
* Encourages reusable style definitions.
* Improves code readability.
* Makes style maintenance easier.
* Supports style composition through arrays.

# 🗁 React Native Style Properties

React Native supports many style properties for controlling component appearance and layout.

| Category | Common Properties |
|---|---|
| Layout | `display`, `position`, `flex`, `zIndex` |
| Dimensions | `width`, `height`, `minWidth`, `maxWidth` |
| Spacing | `margin`, `padding`, `gap` |
| Flexbox | `flexDirection`, `justifyContent`, `alignItems` |
| Background | `backgroundColor` |
| Typography | `fontSize`, `fontWeight`, `fontFamily` |
| Borders | `borderWidth`, `borderColor`, `borderRadius` |
| Shadows | `shadowColor`, `shadowOpacity`, `elevation` |
| Positioning | `top`, `right`, `bottom`, `left` |
| Overflow | `overflow` |
| Transformation | `transform`, `opacity` |

# 🗁 Dimensions and Units

React Native uses density-independent pixels for most layout dimensions.

A numeric value such as `width: 100` represents 100 logical layout units, not necessarily 100 physical screen pixels.

**Example:**

```tsx
import React from 'react';

import {
  View,
  StyleSheet
} from 'react-native';

function DimensionExample() {
  return (
    <View style={styles.container}>
      <View style={styles.box} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20
  },

  box: {
    width: 150,
    height: 100,
    backgroundColor: '#2563eb'
  }
});

export default DimensionExample;
```

**Common dimension properties:**

| Property | Purpose |
|---|---|
| `width` | Sets component width |
| `height` | Sets component height |
| `minWidth` | Sets minimum width |
| `maxWidth` | Sets maximum width |
| `minHeight` | Sets minimum height |
| `maxHeight` | Sets maximum height |
| `aspectRatio` | Defines width-to-height ratio |

**Percentage dimensions**

Percentage dimensions are relative to the containing element.

```tsx
import React from 'react';

import {
  View,
  StyleSheet
} from 'react-native';

function PercentageExample() {
  return (
    <View style={styles.parent}>
      <View style={styles.child} />
    </View>
  );
}

const styles = StyleSheet.create({
  parent: {
    width: '100%',
    height: 200,
    backgroundColor: '#e5e7eb'
  },

  child: {
    width: '50%',
    height: '50%',
    backgroundColor: '#2563eb'
  }
});

export default PercentageExample;
```

Percentage dimensions depend on the dimensions of the containing element.

# 🗁 Flexbox Layout

Flexbox is the primary layout system in React Native.

It allows developers to arrange components horizontally or vertically and control how available space is distributed.

React Native uses Flexbox with different defaults from web CSS.

Important differences include:

* `flexDirection` defaults to `column`.
* `alignContent` defaults to `flex-start`.
* `flexShrink` defaults to `0`.
* The main axis follows the selected `flexDirection`.

**Flexbox properties:**

| Property | Purpose |
|---|---|
| `flex` | Controls flexible space allocation |
| `flexDirection` | Defines the main axis direction |
| `justifyContent` | Aligns children along the main axis |
| `alignItems` | Aligns children along the cross axis |
| `alignSelf` | Overrides alignment for one child |
| `flexWrap` | Controls whether children wrap |
| `flexGrow` | Controls how remaining space is distributed |
| `flexShrink` | Controls how items shrink |
| `flexBasis` | Defines the initial main-axis size |
| `gap` | Defines spacing between children |
| `rowGap` | Defines vertical spacing between rows |
| `columnGap` | Defines horizontal spacing between columns |

**Flexbox structure:**

```mermaid
flowchart TD
    A["Flex Container"] --> B["Main Axis"]
    A --> C["Cross Axis"]
    B --> D["flexDirection"]
    B --> E["justifyContent"]
    C --> F["alignItems"]
    C --> G["alignSelf"]
```

# 🗁 Flex Direction

`flexDirection` determines the direction in which child components are arranged.

Supported values:

* `column`
* `column-reverse`
* `row`
* `row-reverse`

**Column layout:**

```tsx
<View style={{ flexDirection: 'column' }}>
  <View style={{ width: 80, height: 50, backgroundColor: 'red' }} />
  <View style={{ width: 80, height: 50, backgroundColor: 'blue' }} />
  <View style={{ width: 80, height: 50, backgroundColor: 'green' }} />
</View>
```

**Row layout:**

```tsx
<View style={{ flexDirection: 'row' }}>
  <View style={{ width: 80, height: 50, backgroundColor: 'red' }} />
  <View style={{ width: 80, height: 50, backgroundColor: 'blue' }} />
  <View style={{ width: 80, height: 50, backgroundColor: 'green' }} />
</View>
```

# 🗁 Justify Content

`justifyContent` controls how children are distributed along the main axis.

Supported values include:

| Value | Behavior |
|---|---|
| `flex-start` | Aligns children at the beginning |
| `flex-end` | Aligns children at the end |
| `center` | Centers children |
| `space-between` | Places equal space between children |
| `space-around` | Distributes space around children |
| `space-evenly` | Distributes equal spacing between and around children |

**Example:**

```tsx
<View
  style={{
    flex: 1,
    flexDirection: 'row',
    justifyContent: 'space-between',
    padding: 20
  }}
>
  <Text>Left</Text>
  <Text>Center</Text>
  <Text>Right</Text>
</View>
```

# 🗁 Align Items

`alignItems` controls how children are aligned along the cross axis.

Supported values include:

* `flex-start`
* `flex-end`
* `center`
* `stretch`
* `baseline`

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function AlignmentExample() {
  return (
    <View style={styles.container}>
      <Text style={styles.item}>
        Item One
      </Text>

      <Text style={styles.item}>
        Item Two
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    height: 180,
    flexDirection: 'column',
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#f3f4f6'
  },

  item: {
    padding: 10,
    backgroundColor: '#bfdbfe',
    margin: 5
  }
});

export default AlignmentExample;
```

# 🗁 Flex Property

The `flex` property controls how a component participates in available space distribution.

A common use is making a screen container fill the available space.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function FlexExample() {
  return (
    <View style={styles.container}>
      <View style={styles.header}>
        <Text>Header</Text>
      </View>

      <View style={styles.content}>
        <Text>Main Content</Text>
      </View>

      <View style={styles.footer}>
        <Text>Footer</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1
  },

  header: {
    height: 60,
    backgroundColor: '#bfdbfe',
    justifyContent: 'center',
    alignItems: 'center'
  },

  content: {
    flex: 1,
    backgroundColor: '#f3f4f6',
    justifyContent: 'center',
    alignItems: 'center'
  },

  footer: {
    height: 60,
    backgroundColor: '#bbf7d0',
    justifyContent: 'center',
    alignItems: 'center'
  }
});

export default FlexExample;
```

The content area receives the remaining available space.

# 🗁 Flex Wrap and Gap

`flexWrap` determines whether child components remain on one line or wrap into additional lines.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function FlexWrapExample() {
  return (
    <View style={styles.container}>
      {['React', 'JavaScript', 'TypeScript', 'Node.js', 'Mobile'].map(
        item => (
          <Text key={item} style={styles.tag}>
            {item}
          </Text>
        )
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 10,
    padding: 20
  },

  tag: {
    padding: 12,
    backgroundColor: '#dbeafe',
    borderRadius: 8
  }
});

export default FlexWrapExample;
```

`gap`, `rowGap`, and `columnGap` provide spacing between child elements without adding margins to individual children.

# 🗁 Positioning

React Native supports relative and absolute positioning.

**Relative positioning**

Relative positioning keeps a component in the normal layout flow while allowing it to be visually offset from its original position.

```tsx
<View
  style={{
    width: 120,
    height: 80,
    backgroundColor: '#bfdbfe',
    position: 'relative',
    top: 10
  }}
/>
```

**Absolute positioning**

Absolute positioning removes a component from the normal layout flow and positions it relative to its containing block.

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function AbsolutePositionExample() {
  return (
    <View style={styles.container}>
      <Text>Product Image</Text>

      <View style={styles.badge}>
        <Text style={styles.badgeText}>
          Sale
        </Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    height: 180,
    backgroundColor: '#e5e7eb',
    position: 'relative',
    justifyContent: 'center',
    alignItems: 'center'
  },

  badge: {
    position: 'absolute',
    top: 10,
    right: 10,
    backgroundColor: '#dc2626',
    padding: 8,
    borderRadius: 6
  },

  badgeText: {
    color: '#ffffff',
    fontWeight: 'bold'
  }
});

export default AbsolutePositionExample;
```

**Positioning properties:**

| Property | Purpose |
|---|---|
| `position` | Defines positioning behavior |
| `top` | Sets top offset |
| `right` | Sets right offset |
| `bottom` | Sets bottom offset |
| `left` | Sets left offset |
| `zIndex` | Controls stacking order |

# 🗁 Margin and Padding

Margin and padding control spacing around and inside components.

**Margin**

Margin creates space outside a component's border.

**Padding**

Padding creates space between a component's content and its border.

```mermaid
flowchart TD
    A["Component"] --> B["Margin: Outside Spacing"]
    A --> C["Border"]
    C --> D["Padding: Inside Spacing"]
    D --> E["Content"]
```

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function SpacingExample() {
  return (
    <View style={styles.container}>
      <Text style={styles.card}>
        React Native Styling
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20
  },

  card: {
    margin: 10,
    padding: 20,
    backgroundColor: '#dbeafe',
    borderRadius: 10
  }
});

export default SpacingExample;
```

**Spacing properties:**

| Property | Purpose |
|---|---|
| `margin` | Sets all outer margins |
| `marginTop` | Sets top margin |
| `marginBottom` | Sets bottom margin |
| `marginLeft` | Sets left margin |
| `marginRight` | Sets right margin |
| `marginHorizontal` | Sets left and right margins |
| `marginVertical` | Sets top and bottom margins |
| `padding` | Sets all inner padding |
| `paddingTop` | Sets top padding |
| `paddingBottom` | Sets bottom padding |
| `paddingHorizontal` | Sets horizontal padding |
| `paddingVertical` | Sets vertical padding |

React Native also supports logical spacing properties such as `marginStart`, `marginEnd`, `paddingStart`, and `paddingEnd`. These help support right-to-left and left-to-right layouts.

# 🗁 Background Colors

The `backgroundColor` property defines the background color of a component.

React Native supports common color formats.

**Hexadecimal:**

```tsx
<View
  style={{
    backgroundColor: '#2563eb',
    padding: 20
  }}
/>
```

**RGB:**

```tsx
<View
  style={{
    backgroundColor: 'rgb(37, 99, 235)',
    padding: 20
  }}
/>
```

**RGBA:**

```tsx
<View
  style={{
    backgroundColor: 'rgba(37, 99, 235, 0.5)',
    padding: 20
  }}
/>
```

**Named colors:**

```tsx
<View
  style={{
    backgroundColor: 'tomato',
    padding: 20
  }}
/>
```

**Transparent backgrounds:**

```tsx
<View
  style={{
    backgroundColor: 'transparent'
  }}
/>
```

# 🗁 Typography

Typography controls the appearance of text.

React Native provides several properties for controlling text size, weight, alignment, spacing, and decoration.

**Important typography properties:**

| Property | Purpose |
|---|---|
| `fontSize` | Controls text size |
| `fontWeight` | Controls text thickness |
| `fontFamily` | Selects a font family |
| `fontStyle` | Defines normal or italic text |
| `color` | Sets text color |
| `textAlign` | Controls horizontal alignment |
| `textAlignVertical` | Controls vertical alignment where supported |
| `lineHeight` | Controls line spacing |
| `letterSpacing` | Controls character spacing |
| `textDecorationLine` | Adds underline or line-through |
| `textTransform` | Controls capitalization |
| `includeFontPadding` | Controls additional font padding on Android |

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function TypographyExample() {
  return (
    <View style={styles.container}>
      <Text style={styles.heading}>
        React Native
      </Text>

      <Text style={styles.subtitle}>
        Cross-platform mobile development
      </Text>

      <Text style={styles.description}>
        Build mobile applications with reusable components.
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20
  },

  heading: {
    fontSize: 28,
    fontWeight: 'bold',
    color: '#111827'
  },

  subtitle: {
    fontSize: 16,
    fontWeight: '600',
    color: '#2563eb',
    marginTop: 8
  },

  description: {
    fontSize: 14,
    lineHeight: 22,
    color: '#6b7280',
    marginTop: 12
  }
});

export default TypographyExample;
```

# 🗁 Custom Fonts

Custom fonts allow applications to use typography that matches their design system.

Fonts must be included in the application and configured according to the development workflow.

**Example using a configured font family:**

```tsx
import React from 'react';

import {
  Text,
  StyleSheet
} from 'react-native';

function CustomFontExample() {
  return (
    <Text style={styles.text}>
      Custom Typography
    </Text>
  );
}

const styles = StyleSheet.create({
  text: {
    fontFamily: 'Roboto',
    fontSize: 24,
    fontWeight: 'bold'
  }
});

export default CustomFontExample;
```

The font family name must match the font registered or made available by the application. Font loading and registration differ between Expo and bare React Native projects.

# 🗁 Borders and Border Radius

Borders define the edges of components.

`borderRadius` creates rounded corners.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

function BorderExample() {
  return (
    <View style={styles.card}>
      <Text style={styles.text}>
        Rounded Card
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 20,
    borderWidth: 2,
    borderColor: '#2563eb',
    borderRadius: 12,
    backgroundColor: '#eff6ff'
  },

  text: {
    fontSize: 18,
    fontWeight: 'bold'
  }
});

export default BorderExample;
```

**Border properties:**

| Property | Purpose |
|---|---|
| `borderWidth` | Sets border thickness |
| `borderColor` | Sets border color |
| `borderStyle` | Defines border style |
| `borderRadius` | Rounds all corners |
| `borderTopWidth` | Sets top border thickness |
| `borderBottomWidth` | Sets bottom border thickness |
| `borderLeftWidth` | Sets left border thickness |
| `borderRightWidth` | Sets right border thickness |

React Native also supports individual corner radius properties such as `borderTopLeftRadius` and `borderBottomRightRadius`.

# 🗁 Shadows and Elevation

Shadows create depth and visual separation between interface elements.

React Native uses different shadow mechanisms on iOS and Android.

**iOS shadow properties:**

| Property | Purpose |
|---|---|
| `shadowColor` | Defines shadow color |
| `shadowOffset` | Defines shadow displacement |
| `shadowOpacity` | Defines shadow transparency |
| `shadowRadius` | Controls shadow blur |

**Android elevation**

Android uses the `elevation` property for native elevation and shadow rendering.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet,
  Platform
} from 'react-native';

function ShadowExample() {
  return (
    <View style={styles.card}>
      <Text>
        Elevated Card
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 24,
    backgroundColor: '#ffffff',
    borderRadius: 12,

    ...Platform.select({
      ios: {
        shadowColor: '#000000',
        shadowOffset: {
          width: 0,
          height: 3
        },
        shadowOpacity: 0.15,
        shadowRadius: 6
      },

      android: {
        elevation: 5
      }
    })
  }
});

export default ShadowExample;
```

Shadow rendering can vary by operating system and device. Test the result on both platforms.

# 🗁 Opacity

The `opacity` property controls the transparency of a component.

Its value ranges from `0` to `1`.

* `0`: Fully transparent.
* `0.5`: 50% opacity.
* `1`: Fully opaque.

**Example:**

```tsx
<View
  style={{
    width: 150,
    height: 100,
    backgroundColor: '#2563eb',
    opacity: 0.5
  }}
/>
```

Opacity affects the entire component, including its children.

# 🗁 Transformations

The `transform` property applies visual transformations to components.

Supported transformations include:

* `translateX`
* `translateY`
* `scale`
* `scaleX`
* `scaleY`
* `rotate`
* `rotateX`
* `rotateY`
* `rotateZ`
* `skewX`
* `skewY`

**Example:**

```tsx
import React from 'react';

import {
  View,
  StyleSheet
} from 'react-native';

function TransformExample() {
  return (
    <View style={styles.container}>
      <View style={styles.box} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center'
  },

  box: {
    width: 100,
    height: 100,
    backgroundColor: '#2563eb',
    transform: [
      { rotate: '15deg' },
      { scale: 1.1 },
      { translateX: 10 }
    ]
  }
});

export default TransformExample;
```

Transformations change the visual appearance without changing the component's original layout allocation.

# 🗁 Responsive Styling

Responsive styling allows an application interface to adapt to different screen dimensions and device configurations.

Mobile devices have different:

* Screen widths.
* Screen heights.
* Pixel densities.
* Orientations.
* Safe area dimensions.
* Font scaling settings.

A responsive interface should adapt to these differences rather than relying on fixed dimensions everywhere.

**Using useWindowDimensions**

The `useWindowDimensions` hook provides the current window width, height, and font scale.

It updates when the window dimensions or font scale change.

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet,
  useWindowDimensions
} from 'react-native';

function ResponsiveScreen() {
  const { width } = useWindowDimensions();

  const isTablet = width >= 768;

  return (
    <View
      style={[
        styles.container,
        isTablet && styles.tabletContainer
      ]}
    >
      <Text style={styles.title}>
        Responsive Interface
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 16
  },

  tabletContainer: {
    paddingHorizontal: 48
  },

  title: {
    fontSize: 22,
    fontWeight: 'bold'
  }
});

export default ResponsiveScreen;
```

**Responsive layout techniques:**

* Prefer Flexbox for flexible layouts.
* Use percentages where appropriate.
* Use `useWindowDimensions` for window-dependent decisions.
* Apply minimum and maximum dimensions when needed.
* Avoid unnecessary fixed widths.
* Support portrait and landscape orientations.
* Test on multiple screen sizes.
* Account for text scaling and accessibility.

# 🗁 Platform-Specific Styling

Some styling properties behave differently across Android and iOS.

React Native provides the `Platform` module and `Platform.select()` to define platform-specific styles.

**Using Platform.select:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet,
  Platform
} from 'react-native';

function PlatformStyleExample() {
  return (
    <View style={styles.container}>
      <Text>
        Platform-Specific Styling
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20,

    ...Platform.select({
      ios: {
        backgroundColor: '#dbeafe',
        borderRadius: 14
      },

      android: {
        backgroundColor: '#dcfce7',
        borderRadius: 8
      },

      default: {
        backgroundColor: '#f3f4f6'
      }
    })
  }
});

export default PlatformStyleExample;
```

**Platform-specific files**

For substantial differences, separate files can be used:

```text
components/
├── CustomCard.tsx
├── CustomCard.ios.tsx
└── CustomCard.android.tsx
```

Use platform-specific styling only when the interface genuinely requires different behavior.

# 🗁 Safe Area Styling

Safe areas protect application content from overlapping with system interface elements such as:

* Status bars.
* Notches.
* Camera cutouts.
* Home indicators.
* Rounded screen corners.

The `react-native-safe-area-context` library provides safe area information and components.

**Installation:**

```bash
npm install react-native-safe-area-context
```

**Example:**

```tsx
import React from 'react';

import {
  Text,
  StyleSheet
} from 'react-native';

import {
  SafeAreaView
} from 'react-native-safe-area-context';

function SafeAreaExample() {
  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>
        Safe Area Screen
      </Text>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20
  },

  title: {
    fontSize: 22,
    fontWeight: 'bold'
  }
});

export default SafeAreaExample;
```

In a complete application, configure the safe area provider at the application root as required by the library.

# 🗁 Dark Mode and Theme Styling

Many applications support light and dark themes.

React Native provides `useColorScheme()` to detect the current system color scheme.

**Example:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet,
  useColorScheme
} from 'react-native';

function ThemeExample() {
  const colorScheme = useColorScheme();

  const isDark = colorScheme === 'dark';

  return (
    <View
      style={[
        styles.container,
        {
          backgroundColor: isDark ? '#111827' : '#ffffff'
        }
      ]}
    >
      <Text
        style={{
          color: isDark ? '#ffffff' : '#111827'
        }}
      >
        Theme-aware Interface
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center'
  }
});

export default ThemeExample;
```

**Theme architecture**

For larger applications, define centralized design tokens.

```tsx
export const lightTheme = {
  colors: {
    background: '#ffffff',
    surface: '#f3f4f6',
    text: '#111827',
    primary: '#2563eb',
    border: '#d1d5db'
  }
};

export const darkTheme = {
  colors: {
    background: '#111827',
    surface: '#1f2937',
    text: '#f9fafb',
    primary: '#60a5fa',
    border: '#374151'
  }
};
```

A theme provider or context can distribute the selected theme throughout the application.

# 🗁 Design Tokens

Design tokens are reusable values that define the visual language of an application.

They help maintain consistency across screens and components.

**Common design tokens:**

| Token Category | Examples |
|---|---|
| Colors | Primary, secondary, background, text |
| Spacing | 4, 8, 12, 16, 24 |
| Typography | Font sizes and weights |
| Radius | Small, medium, large |
| Elevation | Card and modal shadows |
| Dimensions | Header and navigation heights |

**Example token structure:**

```tsx
export const tokens = {
  colors: {
    primary: '#2563eb',
    secondary: '#64748b',
    background: '#ffffff',
    surface: '#f8fafc',
    text: '#0f172a',
    muted: '#64748b',
    border: '#e2e8f0',
    danger: '#dc2626',
    success: '#16a34a'
  },

  spacing: {
    xs: 4,
    sm: 8,
    md: 16,
    lg: 24,
    xl: 32
  },

  radius: {
    sm: 4,
    md: 8,
    lg: 16,
    full: 999
  },

  typography: {
    small: 12,
    body: 16,
    subtitle: 18,
    heading: 24,
    display: 32
  }
};
```

**Using design tokens:**

```tsx
import React from 'react';

import {
  View,
  Text,
  StyleSheet
} from 'react-native';

import {
  tokens
} from './tokens';

function TokenExample() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>
        Design Tokens
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: tokens.spacing.lg,
    backgroundColor: tokens.colors.surface,
    borderRadius: tokens.radius.lg
  },

  title: {
    fontSize: tokens.typography.heading,
    color: tokens.colors.text
  }
});

export default TokenExample;
```

# 🗁 Styling Scrollable Interfaces

Scrollable interfaces often need separate styling for the scroll container and its content.

`style` controls the scrollable component itself, while `contentContainerStyle` controls the inner content container.

**Example:**

```tsx
import React from 'react';

import {
  ScrollView,
  View,
  Text,
  StyleSheet
} from 'react-native';

function ScrollableLayout() {
  return (
    <ScrollView
      style={styles.scroll}
      contentContainerStyle={styles.content}
    >
      {Array.from({ length: 10 }, (_, index) => (
        <View key={index} style={styles.card}>
          <Text>
            Item {index + 1}
          </Text>
        </View>
      ))}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  scroll: {
    flex: 1,
    backgroundColor: '#f3f4f6'
  },

  content: {
    padding: 16,
    gap: 12
  },

  card: {
    padding: 20,
    backgroundColor: '#ffffff',
    borderRadius: 10
  }
});

export default ScrollableLayout;
```

# 🗁 Styling Forms

Forms combine text inputs, labels, buttons, validation messages, and layout containers.

A consistent form design improves readability and usability.

**Example:**

```tsx
import React, { useState } from 'react';

import {
  View,
  Text,
  TextInput,
  Pressable,
  StyleSheet
} from 'react-native';

function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  return (
    <View style={styles.container}>
      <Text style={styles.heading}>
        Login
      </Text>

      <Text style={styles.label}>
        Email
      </Text>

      <TextInput
        style={styles.input}
        placeholder="Enter email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
      />

      <Text style={styles.label}>
        Password
      </Text>

      <TextInput
        style={styles.input}
        placeholder="Enter password"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
      />

      <Pressable style={styles.button}>
        <Text style={styles.buttonText}>
          Sign In
        </Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 24,
    justifyContent: 'center',
    gap: 10
  },

  heading: {
    fontSize: 28,
    fontWeight: 'bold',
    marginBottom: 16
  },

  label: {
    fontSize: 14,
    fontWeight: '600'
  },

  input: {
    height: 48,
    borderWidth: 1,
    borderColor: '#d1d5db',
    borderRadius: 8,
    paddingHorizontal: 12
  },

  button: {
    marginTop: 12,
    padding: 14,
    backgroundColor: '#2563eb',
    borderRadius: 8
  },

  buttonText: {
    color: '#ffffff',
    fontWeight: 'bold',
    textAlign: 'center'
  }
});

export default LoginForm;
```

# 🗁 Styling Libraries and Solutions

Several libraries and styling approaches are available for React Native applications.

| Solution | Description |
|---|---|
| StyleSheet | Built-in React Native styling API |
| NativeWind | Tailwind CSS-inspired utility styling |
| Unistyles | Responsive and theme-oriented styling |
| Restyle | Theme-based component styling |
| styled-components | Component-based styling with tagged templates |
| Emotion | CSS-in-JS styling solution |

**NativeWind**

NativeWind provides utility-class styling inspired by Tailwind CSS.

Example:

```tsx
import React from 'react';

import {
  Text,
  View
} from 'react-native';

function NativeWindExample() {
  return (
    <View className="flex-1 items-center justify-center bg-gray-100">
      <Text className="text-2xl font-bold text-blue-600">
        React Native
      </Text>
    </View>
  );
}

export default NativeWindExample;
```

The `className` syntax requires NativeWind and its associated project configuration. It is not a built-in React Native property.

**styled-components**

Example:

```tsx
import React from 'react';

import styled from 'styled-components/native';

const Container = styled.View`
  flex: 1;
  justify-content: center;
  align-items: center;
  background-color: #f3f4f6;
`;

const Title = styled.Text`
  font-size: 24px;
  font-weight: bold;
  color: #2563eb;
`;

function StyledComponentsExample() {
  return (
    <Container>
      <Title>
        Styled Components
      </Title>
    </Container>
  );
}

export default StyledComponentsExample;
```

Choose a styling solution according to project requirements, team preferences, ecosystem compatibility, and maintainability.

# 🗁 Common Styling Mistakes

**Using web CSS syntax**

Incorrect:

```css
.container {
  display: flex;
  flex-direction: column;
  background-color: red;
}
```

This is traditional CSS and cannot be used directly as a React Native component style.

Correct:

```tsx
<View
  style={{
    flexDirection: 'column',
    backgroundColor: 'red'
  }}
/>
```

**Using unsupported CSS properties**

React Native does not support every CSS property or browser layout feature.

Always consult the React Native style property documentation.

**Forgetting the default flex direction**

React Native uses `column` as the default `flexDirection`, unlike web Flexbox, which defaults to `row`.

**Using fixed dimensions everywhere**

Fixed dimensions can cause clipping or excessive empty space on different screen sizes.

Prefer flexible layouts where appropriate.

**Applying too many inline styles**

Excessive inline styling makes complex components harder to maintain.

Use `StyleSheet.create()` or a consistent styling system.

**Ignoring platform differences**

Some shadows, text rendering, and native behaviors differ between Android and iOS.

Test both platforms.

**Ignoring safe areas**

Content can overlap system interface elements if safe area insets are not handled correctly.

**Overusing absolute positioning**

Absolute positioning can make layouts fragile when content or screen dimensions change.

Prefer Flexbox for normal application layouts.

# 🗁 Styling Best Practices

* Use `StyleSheet.create()` for organized component styles.
* Keep styling responsibilities close to their components.
* Define reusable design tokens.
* Use Flexbox for most application layouts.
* Prefer flexible dimensions over unnecessary fixed widths and heights.
* Use consistent spacing and typography scales.
* Create centralized light and dark themes when needed.
* Support different screen sizes and orientations.
* Consider accessibility and text scaling.
* Handle safe areas correctly.
* Test styling on Android and iOS.
* Avoid unnecessary absolute positioning.
* Use platform-specific styles only when justified.
* Select styling libraries based on actual project requirements.
* Keep visual design consistent across the application.

# 🗁 Practical Exercises

**Exercise 1: Build a Profile Card**

Requirements:

* Create a profile card.
* Add a profile image.
* Display a name and role.
* Apply padding, borders, and rounded corners.
* Add a subtle platform-appropriate shadow.

**Exercise 2: Create a Flexbox Layout**

Requirements:

* Create a header, content area, and footer.
* Use `flex: 1` for the content area.
* Center content using Flexbox.
* Add consistent spacing.

**Exercise 3: Build a Responsive Grid**

Requirements:

* Display multiple product cards.
* Use `flexDirection: 'row'`.
* Enable wrapping.
* Use `gap`.
* Adapt the layout according to window width.

**Exercise 4: Create a Login Screen**

Requirements:

* Add email and password inputs.
* Create a styled login button.
* Apply consistent typography.
* Add input spacing.
* Handle keyboard visibility.

**Exercise 5: Implement Dark Mode**

Requirements:

* Detect the system color scheme.
* Create light and dark color palettes.
* Apply theme colors to screen components.
* Keep the design consistent.

**Exercise 6: Build a Product Card Collection**

Requirements:

* Create reusable product cards.
* Display product images and prices.
* Apply consistent dimensions.
* Use Flexbox for layout.
* Support different screen widths.

**Exercise 7: Create a Theme System**

Requirements:

* Define color tokens.
* Define spacing tokens.
* Define typography tokens.
* Create a reusable theme object.
* Apply tokens across multiple components.

# 🗁 Official Documentation and Resources

* [React Native Style](https://reactnative.dev/docs/style)
* [React Native StyleSheet](https://reactnative.dev/docs/stylesheet)
* [React Native Flexbox](https://reactnative.dev/docs/flexbox)
* [React Native Dimensions](https://reactnative.dev/docs/dimensions)
* [React Native useWindowDimensions](https://reactnative.dev/docs/usewindowdimensions)
* [React Native Platform](https://reactnative.dev/docs/platform)
* [React Native Appearance](https://reactnative.dev/docs/appearance)
* [React Native useColorScheme](https://reactnative.dev/docs/usecolorscheme)
* [React Native Safe Area Context](https://github.com/AppAndFlow/react-native-safe-area-context)
* [NativeWind](https://www.nativewind.dev/)
* [styled-components](https://styled-components.com/)

# 🗁 Key Takeaways

* React Native uses JavaScript objects for styling rather than traditional CSS files.
* `StyleSheet.create()` organizes reusable style definitions.
* Inline styles and style arrays support dynamic styling.
* Flexbox is the primary layout system.
* React Native uses `column` as its default flex direction.
* Dimensions are generally expressed in density-independent logical units.
* Margin and padding control external and internal spacing.
* Typography properties control text appearance.
* Borders, shadows, opacity, and transformations improve visual presentation.
* Responsive styling adapts interfaces to different screen dimensions.
* `Platform.select()` supports platform-specific styling.
* Safe area handling protects content from system interface elements.
* `useColorScheme()` helps implement system-aware themes.
* Design tokens improve consistency and maintainability.
* Styling libraries can provide alternative approaches for larger applications.
