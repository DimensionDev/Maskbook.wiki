The design of customizable Maskbook UI is inspired by the theme system of [Material-UI](https://material-ui.com/).

Components will accept CSS overwrite by the `classes` attribute, Props overwrite by the `InnerComponentNameProps` attribute, Component replacement by the `InnerComponentNameComponent`.

## Overwrite by props

For example: `<AdditionalPostBoxUI />` accepts classes with keys `root, header, inputArea, avatar` and accepts Props overwrite of the inner component `SelectPeopleAndGroupsProps?: Partial<SelectPeopleAndGroupsUIProps>` and `ChooseIdentityProps?: Partial<ChooseIdentityProps>`

The `<AddToKeyStore />` accepts the following overwrite
```ts
completeComponentProps?: Partial<SuccessProps>
completeComponent?: React.ComponentType
waitingComponentProps?: Partial<WaitingProps>
waitingComponent?: React.ComponentType
failedComponentProps?: Partial<FailedProps>
failedComponent?: React.ComponentType<FailedProps>
```

## With SocialNetworkProvider

If you're using the default implementation of `injectCommentBox`, `injectComments` or `injectPostInspector`, you can theme the components in the following way.

```ts
injectPostCommentsDefault(
    {}, // config
    // props overwrite, as you can see, you can specify any inner props.
    classes => ({
        successComponentProps: { ChipProps: { classes: { label: classes.postCommentLabel } } },
    }),
    // This is a React hooks from the `@material-ui` library.
    makeStyles({
        postCommentLabel: { opacity: 0.5 },
    }),
)
```