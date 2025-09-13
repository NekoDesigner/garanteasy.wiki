# GarantEasy Mobile App Project 📱

## What is GarantEasy ? 🤔

GarantEasy is a mobile application designed to help users store and manage the warranties of their products. The app notifies users when a product's warranty is nearing its expiration date, ensuring they never miss an important deadline.

## Build

‼️ This application use **React Native Expo SDK 53** and **Expo Router**. It is very important for building.

## Application base structure

- All design system (Example: Button, Chips, Card, etc) is stored inside the components UI directory
- All components need have `.stories.tsx` file and `__tests__` and directory with tests before pushing
- All screens must be create inside the `screens` directory
- The State is manage by the [Zustand](https://zustand-demo.pmnd.rs/) library
- Use a [sqlite db](https://docs.expo.dev/versions/latest/sdk/sqlite/)
- Use [Husky](https://typicode.github.io/husky/get-started.html) for better commit

## How to commit

Create a correct formatted commit, install [commitizen](https://www.npmjs.com/package/commitizen) and run :

```shell
git add . && cz commit
```

## How to deploy ? 🚀

### Production

For deploying app to production, merge `main` inside `deploy` branch.

### Staging

For deploying app to staging for testeurs, merge `main` inside `staging` branch
For generate build from localhost :

```shell
./scripts/eas.sh
```

## Todo

- [ ] Configure Expo for auto deploying from `deploy` branch
- [x] Configure Expo for auto deploying profile `test` from `staging` branch
- [ ] Create discord WebHook on merge on `deploy` branch
- [x] Forbidden direct push to `main` branch (only by mergin pull request)
- [x] Run linter fix automatically before committing