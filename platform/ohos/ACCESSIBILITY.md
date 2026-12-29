# Accessibility on OpenHarmony

## What works now

- The mail UI is one ArkUI `XComponent` (`SURFACE`) with
  `accessibilityGroup(true)`, `accessibilityText` set to the app name and
  `accessibilityLevel('yes')`. A screen reader announces Flectar Mail as a
  single node.
- ArkUI's own parts (consent screen, system pickers, notifications) keep their
  native text and button roles.
- Reduced motion comes from the system accessibility setting on API 23+ and
  from the app's own Reduce motion setting on older APIs. The layout, keyboard
  navigation and touch targets can be checked with normal accessibility tools,
  and text selection has the native ArkUI magnifier on API 22+.

## Why individual controls are not exposed yet

The native provider API
`OH_ArkUI_NativeModule_GetNativeAccessibilityProvider` is available from API
23 and requires an `ArkUI_NodeHandle` of type `ARKUI_NODE_CUSTOM` (and the
provider callbacks from `native_interface_accessibility.h`). The app surface is
an XComponent `SURFACE`, not an `ARKUI_NODE_CUSTOM`; the XComponent NDK does
not return an accessibility provider. Exposing Slint's controls therefore
needs all of the following, none of which is wired in this port:

1. **A custom ArkUI node over the surface.** Mount a transparent custom
   `FrameNode`/native `ARKUI_NODE_CUSTOM` over the XComponent (or create the
   XComponent inside a custom node host), obtain its `ArkUI_NodeHandle` with
   `OH_ArkUI_GetNodeHandleFromNapiValue`, then call
   `OH_ArkUI_NativeModule_GetNativeAccessibilityProvider` from native code.
   The provider is API 23+; API 22 devices must keep the single-node fallback.
2. **A Slint item-tree adapter.** Walk `WindowInner`'s item tree using
   `i-slint-core::accessibility` (`accessible_descendents`,
   `AccessibleStringProperty`, `AccessibilityAction`, item geometry and focus
   state) and produce one `ArkUI_AccessibilityElementInfo` per accessible item,
   with stable ids, parent/child ids, `Contents`/`AccessibilityText`, roles,
   editable/checkable state, screen rect in physical pixels and supported
   actions.
3. **Query and action callbacks.** Implement
   `findAccessibilityNodeInfosById`, `findAccessibilityNodeInfosByText`,
   `findFocusedAccessibilityNode`, `findNextFocusAccessibilityNode`,
   `executeAccessibilityAction` and `getAccessibilityNodeCursorPosition`.
   Queries must marshal to the Slint thread (the tree is not thread-safe);
   actions such as click, focus, set-text and cursor movement must invoke the
   same Slint callbacks that pointer/keyboard input uses.
4. **Events.** Report node changes, focus moves, text updates and page state
   changes through `OH_ArkUI_SendAccessibilityAsyncEvent` so the screen reader
   follows Slint repaints.

This is a standalone accessibility host feature, not a small footer beside the
text label; the label is deliberately kept so a reader at least names the app
in the meantime.

## Manual checks today

- Screen reader: activates the app; only the app name is announced as one
  group. Individual controls are not reachable yet (expected until step 1–4).
- Reduce motion: system setting on API 23+ and Settings → General → Appearance
  → Reduce motion on every API stop panel/dialog animations.
- Touch: selection magnifier on API 22+, IME cursor and keyboard traversal
  work through Slint's focus handling.
