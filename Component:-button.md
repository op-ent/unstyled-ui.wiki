## Description

Buttons are used primarily for actions. Depending on its variant, its value varies.

## Props

| Name | Type | Default value | Description |
| ---- | ---- | ------------- | ----------- |
| variant | `string` | `""` | The button variant, such as `solid` or `outline`. |
| size | `string` | `""` | The button size, such as `sm` or `md`. |
| color |  `string` | `""` | The button color, such as `primary` or `neutral`. |
| block | `boolean` | `false` | Allows the button to grow to the width of its container. |
| disabled | `boolean` | `false` | Disables the button. |
| loading | `boolean` | `false` | Replaces button text with a spinner, or adds a `loadingText` if set. |
| leftIcon | `React.ReactElement` | - | Icon to display to the left of the button content. |
| rightIcon | `React.ReactElement` | - | Icon to display to the right of the button content. |
| loader | `React.ReactElement`| `<div>...</div>` | Spinner shown when `loading` is set to `true`. |
| loadingText | `string` | - | Adds a custom loading text next to the spinner. |
| loadingPlacement | `"left" \| "right"` | `"left"` | Sets the spinner placement. |
| unstyled | `boolean` | `false` | Disabled any applied styles except the ones in `className` or `style`. |
| as | `React.ElementType` | `button` | Default HTML tag. |

**+ all props derived from `as`**

> **Note:**
>
> If `as` is equal to `button`, then the `type` is also set to `button.`