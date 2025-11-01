# Expo SDK 54 Upgrade Instructions

## Installation Steps

Due to npm registry issues during the automated upgrade, please run these commands manually:

```bash
# Remove old dependencies
rm -rf node_modules

# Install dependencies with yarn
yarn install

# Or use npx expo install to ensure SDK 54 compatibility
npx expo install --fix

# Run expo-doctor to check for issues
npx expo-doctor@latest
```

## Key Changes in SDK 54

### Breaking Changes
- **React Native 0.81** (from 0.63)
- **React 19.1.0** (from 16.13.1)
- **Node.js 20.19.4+** required
- **Reanimated 4.x** (from 2.x) - see migration guide
- **expo-file-system** API changes - legacy API now at `expo-file-system/legacy`
- **Vector icons** updated - some icons may be renamed/removed

### Android Changes
- **Edge-to-edge is now mandatory** (targeting Android 16) - cannot be disabled
- New Architecture support available

### iOS Changes
- **Xcode 16.1+ required** (Xcode 26 recommended)
- Precompiled XCFrameworks for faster builds

## Next Steps

After installation succeeds:
1. Run `npx expo-doctor@latest` to check for common issues
2. Enable New Architecture (separate commit)
3. Configure edge-to-edge mode for Android (separate commit)
4. Test the app thoroughly

## Removed Packages

The following package was removed as it's deprecated:
- `@react-native-community/toolbar-android` - no longer needed

## Reference
- [Expo SDK 54 Changelog](https://expo.dev/changelog/sdk-54)
- [Upgrade Guide](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/)
