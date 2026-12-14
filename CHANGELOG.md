# Changelog

## [1.0.2](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.4.0...v1.0.2) (2026-12-14)


### ⚠ BREAKING CHANGES

* **no-external-store-subscription:** new recommended rule
* **no-empty-effect:** remove rule ([#67](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/issues/67))
* **no-pass-ref-to-parent:** remove rule
* false negatives when references were composed of a combination of state/props/refs upstream, not just one
* shorten name of no-adjust-state-when-a-prop-changes and no-reset-all-state-when-a-prop-changes
* **no-adjust-some-state-when-a-prop-changes:** remove inaccurate "some" from name
* **no-pass-data-to-parent:** add rule

### Features

* add isReactFunctionalHOC utility function for HOC detection ([a1ecd9d](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/a1ecd9de8eb3e5b5f40b076ef10c97eb0043de5d))
* add more context to messages for clarity and actionability ([8a5bd93](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/8a5bd939c7218cf9a3165e3590855cde9241dc6d))
* flag most rules when *any* - not *all* - upstreams are internal ([f91d55e](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/f91d55e6a372c85ee3caff058d94ae095c058c16))
* follow call chains involving aliases ([94ba704](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/94ba7047e5319ca52f77ca88e9a1827d968fa234))
* follow named functions passed to `useEffect`s ([e38585b](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/e38585b1f2079804966cb6cdf00f79d41780174f))
* more idiomatic recommendation for passing to parent inside custom hooks ([7336235](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/73362352bd9fe6318d75c5aa9b4855d2daf69158))
* **no-adjust-state-on-prop-change:** generalize to all external values ([2df5632](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/2df563278680339b14f2c94dcacb00d259809906))
* **no-derived-state:** broaden detection to effect dependencies of _any_ kind ([c992caf](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/c992caf6f610f37870f4e67365ba3a767bf8b848))
* **no-derived-state:** remove `avoidSingleSetter` case ([837ba8a](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/837ba8ab3fb791b1edabb4ad6ff3e8bcd060a6ef))
* **no-derived-state:** separate message for single setter anti-pattern ([49e6bd2](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/49e6bd21bd1787f61c535447565692f249289cff))
* **no-empty-effect:** flag effects with no args ([2d6ff00](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/2d6ff00a9372b6a1cca02e0051e2595cc9760841))
* **no-empty-effect:** remove rule ([#67](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/issues/67)) ([83784a0](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/83784a01acfb38db0d938d4920ce45fa8816336e))
* **no-event-handler:** flag props ([8161eae](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/8161eae4816f5cb72b33b15b06bbedecf553750f))
* **no-external-store-subscription:** new recommended rule ([0203c25](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/0203c25bfe3c445b8689fb02de64d499ba14658f))
* **no-initialize-state:** add arguments to message ([433c656](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/433c65621777e6193fd561bdc945197e844a5420))
* **no-initialize-state:** advise to prefer `useSyncExternalStore` for SSR components ([d04d714](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/d04d71421276901f17bb15b210ff126b4b40a3bf))
* **no-pass-data-to-parent:** add rule ([c2dba57](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/c2dba57e9e1810af2ef2eb068eaf57f27a3d0ba8))
* **no-pass-data-to-parent:** flag data from calls and globals ([f025085](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/f025085168a353e0baab0ef164f781951937042b))
* **no-pass-data-to-parent:** flag non-direct calls ([e377d6f](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/e377d6fa16c014b6dbce6ba741bfb18198353297))
* **no-pass-data-to-parent:** flag passing literals ([1248dcb](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/1248dcb557b502943ffc67cdc1cdf45c9d0cb0a3))
* **no-pass-live-state-to-parent:** narrow check to passing state ([9881bcc](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/9881bcc4190b83d120a6f80f711f020576e052b1))
* **no-pass-ref-to-parent:** new rule, and skip ref event handlers in no-pass-data-to-parent ([fda096f](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/fda096fad58c468fc25c68f08644d4fefe9b1dd2))
* **no-pass-ref-to-parent:** remove rule ([1769cd7](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/1769cd7d997cf6363e98ec05860b77146fb14fef))
* recognize `useReducer` state ([476457a](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/476457a4fcca9c1baa5bb0c935599f28ff1e2364))
* recognize React 19 `use(Context)` as a context read ([6e7f980](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/6e7f9807037b3737708eb0dc14097f5f5e7d4127))
* see through TypeScript-only syntax ([875c43b](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/875c43b3001b9f9e4e2a54ab990613b7b8951386))
* strict config ([7802b52](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/7802b52a6341f781a49fba34b84357d56ab324e5))
* support popular third-party effect wrappers ([1d0261a](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/1d0261a21243b00713f19774047b9d455c2c47dd))
* support renamed React hook imports ([fe3cf53](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/fe3cf535560f935e46994b8b2a6a8cf9d1bceb47))
* treat context values as props ([93526fc](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/93526fc29c466994d0ca6e00ede70fd87b487f08))


### Bug Fixes

* add `homepage` and `bugs.url` to package.json ([e50f774](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/e50f77484f81298e898c810b5c60ad1399322e29))
* allow isHOCProp to accept both React.memo and memo ([a1ecd9d](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/a1ecd9de8eb3e5b5f40b076ef10c97eb0043de5d))
* analyze `const Component = function() {}` components ([558678e](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/558678ed17154543626d7f192243c9508fe55429))
* analyze both derived setter and eventual setter args ([90e3e16](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/90e3e16018d3a40afd2d8ed2f1ea2ab1faf3f058))
* analyze effects with omitted or variable deps ([eaf6af4](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/eaf6af4ee8ccb308a701afac79c4fbf541f43788))
* **config:** name the flat configs ([04e4d24](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/04e4d2411dc798a59794cb26322be7fd29af24ca))
* **config:** stop adding files to the lint set ([f23a37e](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/f23a37eb3b0e42fb2c1a4b856f327bb58c15a64e))
* correct component and hook name detection edge-cases ([68b8632](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/68b8632836a0706e3f9bcd832701a142d223b544))
* correct eslint peerDependency version ([d866f7a](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/d866f7a0bbbccb386a8f885cce6ba944fba112e7))
* descend into `FunctionDeclaration` bodies ([d7b7009](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/d7b70096bfdbb309739aed807d563cd47335ae89))
* detect separately-wrapped HOCs and their props ([27c66f0](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/27c66f036014a5d0b16d8254114fb8f9fe9e2178))
* detect state setter and prop calls via intermediate variables ([6a49f29](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/6a49f2932cea55eb3f5020ecb75650eb21cf1c43))
* do not analyze async IIFEs ([93cbe74](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/93cbe746b002100ff958949eba33757ddc2677f1))
* do not analyze useLayoutEffect - they are likely valid ([43fc7d4](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/43fc7d4af316cb4b17fd254fcd4745fc92622692))
* do not flag calls inside named functions (especially async) ([b9eddc3](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/b9eddc335921ee6d77ec1abf2b4b77226b1d3ecd))
* do not treat calls in `async` functions as synchronous ([f434e52](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/f434e528c2b4d8c0d8d1a0349763b84a3579c86c))
* don't analyze calls to externally-defined async functions ([ef7c124](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/ef7c124377be13d7b5dd8053f8cdde2263970366))
* don't bundle dependencies into dist version ([#45](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/issues/45)) ([52e24f1](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/52e24f1a4976e142842f7a3caf407ebef5ca599b))
* don't fall-through to entire enclosing body when `useEffect` fn arg is opaque ([0fedfb6](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/0fedfb62cc2d0dfb9f3be3e0f9101646cb9b05cf))
* dont consider calls to be prop callbacks when they merely receive a prop arg ([e740fa2](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/e740fa2f8cb4f0f8fbc9e61d94eb5fd194a5cca2))
* false negatives when references were composed of a combination of state/props/refs upstream, not just one ([3b2c770](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/3b2c77047c6210ccfe7c6c9299c9b7f4ea06782c))
* follow call arguments when tracing values ([1c46e09](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/1c46e093f637ae9326303dac008cd81fde6ee073))
* follow member access on aliases ([8f8d9bc](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/8f8d9bc787dfbfa8ac5c065be706155fac195294))
* follow only stable, invoked aliases in call chains ([032bf36](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/032bf36b03274428140bbae78cb9762950997440))
* handle defaults in useState destructuring ([aff0074](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/aff00747b55963cfe1940ed5122d6fe13956a591))
* ignore arguments to upstream calls when searching for state/props ([ffcc524](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/ffcc524057d991defa9ee089a4b097382cc591a2))
* ignore effects with cleanup ([a5e3d05](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/a5e3d0507979e44941447ee9a1a1ec652cd60d61))
* ignore non-function effect callbacks ([fd5d997](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/fd5d99735884c9685000c662e692eebaccf43835))
* ignore setter calls in cleanup function and more generally ([598bbac](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/598bbac1af5d17e24129561156c5c013f33202fb))
* ignore unrelated call arguments when following call chains ([df3ddf6](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/df3ddf6a562302d5c5d328f4f00317dbc3ad01b4))
* lint error before building ([bbdddf3](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/bbdddf316c83267e4a5d1fbb8d978027152d7693))
* name the changing value more precisely in rule messages ([68d12f4](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/68d12f4ac136bf350daa508d699039d0281aecf1))
* name the deletion step in the remaining messages ([97a4aff](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/97a4affc2949315d2340c77e0b19996d8bfc0318))
* **no-adjust-state-on-prop-change:** recommend the previous-value guard instead of a bare render-time setter ([105bdc8](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/105bdc8487698d318214b16b3760a6ad72a87344))
* **no-chain-state-updates:** do not flag when responding to prop changes ([2eb1db8](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/2eb1db856ad063eaa21973c9a48ecbf1bc49c785))
* **no-chain-state-updates:** name the source state and the place to update it ([b132ee7](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/b132ee7bc114149a85cc64df55583581b7d9d6f7))
* **no-derived-state:** account for non-calls when flagging single setter calls ([0f78c1e](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/0f78c1e4c7b3c4eb696787c28324d5770e519efc))
* **no-derived-state:** say to delete the useState call ([1c9ae1c](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/1c9ae1c34636c2b2ba39000846b645ea8a15b917))
* **no-event-handler:** flag at usage instead of declaration ([775c12d](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/775c12dc65c2b6fa5e3239fd69978cddb20c06a4))
* **no-event-handler:** flag conditions in synchronously called helpers ([3aa59f7](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/3aa59f753ad7af50029b406b473f9933ecde686f))
* **no-event-handler:** report each condition source once ([41b0fdb](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/41b0fdbb1488015373e4a5c250a703b0a07a5819))
* **no-event-handler:** report short-circuit guards ([be62a8c](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/be62a8ce87b871cf17022b06807d8cbfd90ecd6f))
* **no-initialize-state:** analyze effects that only have setter in deps ([327e62a](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/327e62a669e5a62ffd5f950259ac235230b5fe5c))
* **no-initialize-state:** fix duplicate quotes and clarify suggested change ([64168fc](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/64168fce929d55420e46ca2a6510999e50900aa4))
* **no-initialize-state:** treat aliased setters in deps as setters ([b7a9b1b](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/b7a9b1b5c95aa0f33ed9db38f7bec35ed97cb774))
* **no-manage-parent:** don't flag when non-prop in deps ([4576b1c](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/4576b1c450ac8e0fe306f6eee4413d518daf3843))
* **no-pass-data-to-parent:** remove duplicated quotes from message ([08e99ac](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/08e99ac71519aefac5d7deccd64db3a3be1dc859))
* **no-pass-live-state-to-parent:** remove duplicated quotes from message ([3d01b27](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/3d01b2760afed9f932116a805ed1cc1bd720c8cd))
* **no-reset-all-state-on-prop-change:** count useState calls instead of state reads ([6781188](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/678118827547b027b9c1c01799d2b4387d2a32ab))
* **no-reset-all-state-on-prop-change:** don't crash when can't find containing component/hook ([e17b288](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/e17b288ecb0956e7a7e4af0d79e0803d6be7df0c))
* **no-reset-all-state-on-prop-change:** false negatives on custom hooks ([1e84440](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/1e8444052e2610ec3c2ef63b357a51dd98e538b1))
* **no-reset-all-state-on-prop-change:** flag when the same setter is called twice ([31f6208](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/31f6208699430212bdbed255d1f5765d7796ef6a))
* **no-reset-all-state-on-prop-change:** handle helper edge cases ([486f5c7](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/486f5c734c49ea3221a3f9dbe4c15d9c389ecd61))
* **no-reset-all-state-on-prop-change:** handle wrapper setters ([98955f4](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/98955f43cdad19ab416b416b7cdb1a4fedd447f4))
* **no-reset-all-state-on-prop-change:** name the component in the key suggestion ([25da5e1](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/25da5e119a8400f30a077cf59b15af9e85cc51e7))
* reduce overlap between no-derived-state, no-chain-state-updates, and no-adjust-state-on-prop-change ([3bbfa50](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/3bbfa50627ffda2b8c55b4cdafa55c2e4613fd3d))
* report the written state for wrapper setters ([48edd9d](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/48edd9d2a9cff57839c8c83195fd3533afd68033))
* resolve overlapping rules; always one rule report per setter per effect ([7c92d21](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/7c92d21eeabd9e56d647fac1742c5782cd8b7ba1))
* stack overflow when effect has recursion ([4e9e245](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/4e9e245a5c895b189c24a29a37f9938fc81d0568))
* standardize code demarcation in rule messages with backticks ([5e27e53](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/5e27e537fa1f9e655ed93b1710d955899394a39b))
* stop defining/recommending browser globals for consumers ([c7392a2](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/c7392a272b3dc1780915913bce08f57197e1f8a9))
* stricter criteria for whether something is state ([093e9a5](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/093e9a55cd5be78f227b4dd2a9381ac087cb1013))
* treat a local alias of a global as external ([949d265](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/949d26577b034015fabf2d394d00c30dd881ce9e))
* treat configured globals like unresolved globals ([cacb0f4](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/cacb0f49975c751e5521fe17331ba08ce7740248))
* treat immediately invoked functions as synchronous ([717e9b5](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/717e9b51a18b9b2571294f36ae91d2a38fd27277))
* **types:** add commonjs type declarations ([6e366dd](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/6e366ddf76255037357b5346a66c2332f64c1425))
* **typescript:** handle import-equals aliases (`import x = A.b`) ([9ac12cd](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/9ac12cd43dcd8ca6b532daeda20805fbaf11de37))
* **types:** type the recommended strict configs ([3060437](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/3060437078a4731787e1aaa83798ec748c076ea5))
* update `package.json#description` ([bf17b54](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/bf17b54a6c56e097746ae40a380f47b9f3ab985d))
* when deps is missing, still run rules that don't rely on them ([ef6ef63](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/ef6ef630051d808fdef59b24ec75e57662aecaf8))


### Miscellaneous Chores

* manual release ([5b59eef](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/5b59eefa35d0acc32774961f526ca9af18aff8fe))
* trigger release ([a4b0a72](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/a4b0a72f179a139e765eceab0ac57844fc69a0c8))
* trigger release ([50cdd97](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/50cdd97af0030df9f3bd9f2932a996a333b83f7d))


### Code Refactoring

* **no-adjust-some-state-when-a-prop-changes:** remove inaccurate "some" from name ([8e26c81](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/8e26c811b562b493871c4b28abb960bf7f4fd0e3))
* shorten name of no-adjust-state-when-a-prop-changes and no-reset-all-state-when-a-prop-changes ([e2d3a49](https://github.com/PetkaAntonovs/eslint-plugin-react-you-might-not-need-an-effect/commit/e2d3a490674c97b2de58d6f0a9adf9656605de87))

## [1.4.0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.3.4...v1.4.0) (2026-12-03)


### Features

* recognize `useReducer` state ([516a0a2](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/516a0a2465e0621e9fa1997d4035b06f7e5ff1e3))
* recognize React 19 `use(Context)` as a context read ([992d060](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/992d060cdc9f3498fdeb518092527d059b032872))


### Bug Fixes

* name the changing value more precisely in rule messages ([b895af7](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/b895af71b46779d30eaf9aa5a6b99fdd9cf01622))
* **no-event-handler:** report each condition source once ([2fbe0db](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/2fbe0db8075d42aa1f8c0abe3f3791add522c25d))
* **no-event-handler:** report short-circuit guards ([9fb44a5](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/9fb44a5414bb4767bf99dacbb39c3c2ad48373ec))

## [1.3.4](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.3.3...v1.3.4) (2026-12-01)


### Bug Fixes

* name the deletion step in the remaining messages ([9923df6](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/9923df6f0c4a255685cd356f2730c3232f24f369))
* **no-adjust-state-on-prop-change:** recommend the previous-value guard instead of a bare render-time setter ([b837a9d](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/b837a9d89c4b1e43cdb5d2ecbc0cd561c3285a2f))
* **no-chain-state-updates:** name the source state and the place to update it ([1a5f687](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/1a5f687b934662abc5ba3dcf7bfdb49828a36047))
* **no-derived-state:** say to delete the useState call ([bfff703](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/bfff7031c047778e736a74fbd882b5e332f2c765))
* **no-initialize-state:** fix duplicate quotes and clarify suggested change ([621383d](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/621383d5497041516a4fca750834e4e51df7a60f))
* **no-reset-all-state-on-prop-change:** name the component in the key suggestion ([c87996a](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/c87996a6322e1a21249fe0d038bf46e0a78c0a0d))
* standardize code demarcation in rule messages with backticks ([afe3def](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/afe3def385aecd60e8752b70ffeaeed8a241258c))

## [1.3.3](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.3.2...v1.3.3) (2026-11-24)


### Bug Fixes

* resolve overlapping rules; always one rule report per setter per effect ([281ef11](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/281ef11d866a82da4357741f1b2d15598221323c))

## [1.3.2](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.3.1...v1.3.2) (2026-11-24)


### Bug Fixes

* **no-event-handler:** flag conditions in synchronously called helpers ([0c86244](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/0c8624451f25804fd311deb536c93a49efe90264))
* **no-reset-all-state-on-prop-change:** handle helper edge cases ([d2e6473](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/d2e647359d591ee1f90b1254f5d6c72f4ee22233))
* **typescript:** handle import-equals aliases (`import x = A.b`) ([b463cf3](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/b463cf3353d32701f194d84c520e6b653330b74e))

## [1.3.1](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.3.0...v1.3.1) (2026-11-22)


### Bug Fixes

* follow call arguments when tracing values ([d8060f4](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/d8060f494b8caa920c516ca902b94287aa76043d))
* treat immediately invoked functions as synchronous ([aa24a42](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/aa24a42f9047ba1f08e104d11d44e24c6fdbe4ac))

## [1.3.0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.2.0...v1.3.0) (2026-11-21)


### Features

* **no-adjust-state-on-prop-change:** generalize to all external values ([cd45adc](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/cd45adc89a534cf12b836ef3cdb2ad096fdfda33))
* **no-derived-state:** broaden detection to effect dependencies of _any_ kind ([47ad2c5](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/47ad2c5607a55e73045ebea1043ddd998606de17))
* **no-pass-data-to-parent:** flag data from calls and globals ([5b51bfb](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/5b51bfb5d46fc360d90d37cb32f5890f79f5b6a2))


### Bug Fixes

* correct component and hook name detection edge-cases ([469d963](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/469d96346bb36e4db93c04a83530197b16612bbb))
* do not treat calls in `async` functions as synchronous ([afe2cee](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/afe2cee7e516940865ebd91cb838803861c41343))
* ignore unrelated call arguments when following call chains ([ee32e75](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/ee32e75d037d46eb64b617efe25735261a5f791a))
* reduce overlap between no-derived-state, no-chain-state-updates, and no-adjust-state-on-prop-change ([8244481](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/824448102d992d8ad7978bda4a627a2bfc10eae0))
* treat a local alias of a global as external ([b7f5130](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/b7f51304a9246f80b0115cc6aa3ad8168e3e6fd5))
* treat configured globals like unresolved globals ([e945b9a](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/e945b9a27533495242856c03761fb0b21e28fc61))

## [1.2.0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.1.0...v1.2.0) (2026-11-08)


### Features

* see through TypeScript-only syntax ([4eeb4ad](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/4eeb4ad935e7a426cf2dafbef10d7cbf31f3133c))
* support popular third-party effect wrappers ([2b32a9e](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/2b32a9e005e4fef60b635b62b25c163b51e5a4fb))
* treat context values as props ([8c1c7ec](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/8c1c7ec7015e6ee5a4be28cb5c0f37dc92717619))


### Bug Fixes

* analyze `const Component = function() {}` components ([d26fee7](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/d26fee7d22569884afd07c4fb7e402e8f54ee865))
* analyze effects with omitted or variable deps ([3e7dc7e](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/3e7dc7e3cf8aa4fd25c7c71b13eb852cfbf60b9b))
* don't fall-through to entire enclosing body when `useEffect` fn arg is opaque ([a7039f3](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/a7039f363a069883ca0cd3b02489acc895746f22))
* follow member access on aliases ([0faca35](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/0faca35e082b0a334e62a3d24451a56c790ac5de))
* follow only stable, invoked aliases in call chains ([54c13f6](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/54c13f6d3ba794892ee042f1336a35ef2740030d))
* handle defaults in useState destructuring ([36bda5f](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/36bda5f59d555282c2ed88387c4af07a1824162e))
* ignore non-function effect callbacks ([e6fa03b](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/e6fa03ba1ac5573d0b4d3e00836207d127df1c3a))
* **no-initialize-state:** treat aliased setters in deps as setters ([997216e](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/997216e2d8e68df6460cb55f6f825445d3d0cb06))
* **no-pass-live-state-to-parent:** remove duplicated quotes from message ([96a22c5](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/96a22c58dce13443cc0aa746545a9004a7761b68))
* **no-reset-all-state-on-prop-change:** count useState calls instead of state reads ([23e5bea](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/23e5bea9d275f4e9095629ed240b2c92ae33accd))
* **no-reset-all-state-on-prop-change:** flag when the same setter is called twice ([80a0ec0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/80a0ec0501be38d90df276cbb155bc32fc277b72))
* **no-reset-all-state-on-prop-change:** handle wrapper setters ([493d052](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/493d052fad67f8e60a2940cc8634193345854e13))
* report the written state for wrapper setters ([7bf9dc9](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/7bf9dc9bec0fd729c6e4848c75b5be167bd501e0))

## [1.1.0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.0.3...v1.1.0) (2026-11-01)


### Features

* support renamed React hook imports ([a4e0f09](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/a4e0f09c8767ffced39d74ab75abc1fb261b6adb))


### Bug Fixes

* **config:** name the flat configs ([b30550d](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/b30550dabbeebdb023a7a25a603b0650daf643f9))
* **config:** stop adding files to the lint set ([fefa3d1](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/fefa3d1e8002438f05b1288224b54fa9f62dd2e6))
* **no-pass-data-to-parent:** remove duplicated quotes from message ([2b2b42a](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/2b2b42afd1ebbb2b390ebdade3b9251e39530f9c))

## [1.0.3](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.0.2...v1.0.3) (2026-10-30)


### Bug Fixes

* stop defining/recommending browser globals for consumers ([b3ed592](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/b3ed592ef14c7c039451d2a68069b39bf446264b))

## [1.0.2](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.0.1...v1.0.2) (2026-08-20)


### Miscellaneous Chores

* trigger release ([3bbeb2c](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/3bbeb2caadf93f326e6cef6da0a6e968c8e40180))

## [1.0.1](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v1.0.0...v1.0.1) (2026-06-15)


### Bug Fixes

* add `homepage` and `bugs.url` to package.json ([a5395f8](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/a5395f81966b075773babd322bd157af65fbf0d5))
* update `package.json#description` ([02d3f3f](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/02d3f3fd6a9bc4f5472562e8f5d1d7b87be01f81))

## [1.0.0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.11.1...v1.0.0) (2026-05-31)

This semantic v1.0.0 release signifies my confidence in the plugin's stability and reliability after many iterations.

Thank you to everyone that contributed real-world issues along the way!

### Miscellaneous Chores

* trigger release ([394a44d](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/394a44d9b66895bad8bc384ed3726f3360798441))

## [0.11.1](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.11.0...v0.11.1) (2026-05-30)


### Features

* add more context to messages for clarity and actionability ([efad9aa](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/efad9aac787c4f906dd4c4445e15baeb77cf9e32))

## [0.11.0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.10.4...v0.11.0) (2026-05-29)


### ⚠ BREAKING CHANGES

* **no-external-store-subscription:** new recommended rule

### Features

* **no-external-store-subscription:** new recommended rule ([83267dc](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/83267dcde6315a5a1509a8edf554086e2a75ee20))

## [0.10.4](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.10.3...v0.10.4) (2026-05-29)


### Features

* follow call chains involving aliases ([ddbbb5d](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/ddbbb5d7458ee57dddf054a4eb879ad38b9faf05))
* follow named functions passed to `useEffect`s ([d98285e](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/d98285e166d520aa02e9ac7b4c6982a8ea86cc60))

## [0.10.3](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.10.2...v0.10.3) (2026-05-28)


### Features

* **no-derived-state:** remove `avoidSingleSetter` case ([06a1874](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/06a187427904fac4893ce12563fb0e7841d18dbf))


### Bug Fixes

* ignore arguments to upstream calls when searching for state/props ([b457d15](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/b457d153cd733c35fca14665bb23928302a753d4))

## [0.10.2](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.10.1...v0.10.2) (2026-05-24)


### Bug Fixes

* **no-event-handler:** flag at usage instead of declaration ([bffa6ab](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/bffa6ab27236c59e38fba9235c8d7e165a00e899))

## [0.10.1](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.10.0...v0.10.1) (2026-05-06)


### Features

* more idiomatic recommendation for passing to parent inside custom hooks ([b0dacf4](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/b0dacf4bacbe746c635f6f4efd3134b2a76173f0))
* **no-event-handler:** flag props ([d246668](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/d246668dc8f4f1c34bd9cc134d539992b38e8cb5))


### Bug Fixes

* **no-initialize-state:** analyze effects that only have setter in deps ([1a7174f](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/1a7174fc1296165fecaa8ef518d7b5b5faaecd8e))
* when deps is missing, still run rules that don't rely on them ([cefdfcd](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/cefdfcdbd1c199be0747997b0de3a4ed9476e657))

## [0.10.0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.9.3...v0.10.0) (2026-05-02)


### ⚠ BREAKING CHANGES

* **no-empty-effect:** remove rule ([#67](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/issues/67))

### Features

* **no-empty-effect:** remove rule ([#67](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/issues/67)) ([1fbc74a](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/1fbc74a2833a84fee2f388fb37102d346e520d52))

## [0.9.3](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.9.2...v0.9.3) (2026-04-08)

### Refactors

* **build**: use tsdown, add publish validation ([cc2101a](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/cc2101a28ae83d4e11c421bbfaee11ffaa26bcb8))

### Miscellaneous Chores

* manual release ([f01d76d](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/f01d76d7e58460106c431f7d4357065688396709))

## [0.9.2](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.9.1...v0.9.2) (2026-03-03)


### Bug Fixes

* dont consider calls to be prop callbacks when they merely receive a prop arg ([3feb48f](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/3feb48f09e21548ff14de1185418794e2b63392e))

## [0.9.1](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.9.0...v0.9.1) (2026-02-15)


### Bug Fixes

* **types:** type the recommended strict configs ([e65513d](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/e65513df307ab26525f30fb026ceaa5870f6af32))

## [0.9.0](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/compare/v0.8.5...v0.9.0) (2026-02-14)


### ⚠ BREAKING CHANGES

* **no-pass-ref-to-parent:** remove rule

### Features

* **no-pass-ref-to-parent:** remove rule ([8428e47](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/commit/8428e477d5d54a24c231f5581c92ee4332a88288))
