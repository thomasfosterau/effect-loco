# @thomasfosterau/effect-loco-swiftui

## 0.0.1

### Patch Changes

- [#63](https://github.com/thomasfosterau/effect-loco/pull/63) [`44d3e5a`](https://github.com/thomasfosterau/effect-loco/commit/44d3e5a9801263a09e93d6975896dab4bb40545e) Thanks [@thomasfosterau](https://github.com/thomasfosterau)! - Drop the unused `@thomasfosterau/effect-codegen*` dependencies. Those packages are now published from effect-codegen; a target adds the one it prints through when it starts using it.

- [#30](https://github.com/thomasfosterau/effect-loco/pull/30) [`8e17609`](https://github.com/thomasfosterau/effect-loco/commit/8e1760964de386ed25577ae9ad5767c4702784f3) Thanks [@thomasfosterau](https://github.com/thomasfosterau)! - Declare the `effect` peer as `^4.0.0` (was `^4.0.7`), per the peer-range policy: no dependency of these packages requires a newer Effect, so the range only widens. The type gate and the unit suites pass with `effect` 4.0.0.
- Updated dependencies [[`8e17609`](https://github.com/thomasfosterau/effect-loco/commit/8e1760964de386ed25577ae9ad5767c4702784f3)]:
  - @thomasfosterau/effect-loco@0.0.1
