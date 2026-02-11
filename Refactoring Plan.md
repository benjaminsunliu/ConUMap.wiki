# Sprint 2

<table style="width: 100%;">
  <thead>
    <tr>
      <th style="width: 30%;">Refactoring Type</th>
      <th style="width: 35%;">Reason</th>
      <th style="width: 35%;">Commit</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Change value to reference</td>
      <td>To unify styles across our app so changes only need to be made in a single location</td>
      <td><a>https://github.com/benjaminsunliu/ConUMap/pull/78/changes/4bf5f4ef2e6d0d0f93f68f9f6055fa1e4b9e50df#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3R6-R25</a></td>
    </tr>
    <tr>
      <td>Rename Variable</td>
      <td>Variable names such as g are unreadable and require extra effort to understand. Renaming it to gestureState makes it more obvious</td>
      <td><a>https://github.com/benjaminsunliu/ConUMap/pull/78/changes/2adf4fee4f893061ffea2bb8aceb430d284344fb#diff-7ea12ea135ab01b0860de25c2f4bfaa34b0f1ce810564cdfee4a9d50b51dbc64R61</a></td>
    </tr>
    <tr>
      <td>Function Caching</td>
      <td>To reduce the number of recomputations of functions, we moved them to useCallbacks</td>
      <td><a>https://github.com/benjaminsunliu/ConUMap/pull/78/changes/9e32500260b08a4a9703395ff1a708e24368f333#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3R32</a></td>
    </tr>
    <tr>
      <td>Move Definition</td>
      <td>Two heavily used type definitions that were placed in a component file were moved to our type definition file for easier maintainability</td>
      <td><a>https://github.com/benjaminsunliu/ConUMap/pull/75/changes/e203b06b783d3d30b63fb42e160eea45c3dfd68a#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3L109-L115</a></td>
    </tr>
    <tr>
      <td>Dead Code</td>
      <td>Removing unused imports helps keep the code readable</td>
      <td><a>https://github.com/benjaminsunliu/ConUMap/pull/79/changes/138b89a96c4373e67dbce65517d103535b3034e8#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9L2</a></td>
    </tr>
    <tr>
      <td>Change value to reference</td>
      <td>To unify styles across our app so changes only need to be made in a single location</td>
      <td><a>https://github.com/benjaminsunliu/ConUMap/pull/79/changes/39d6f4442bb655be402f5f3b0c67d474bf3b318d#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9R9</a></td>
    </tr>
    <tr>
      <td>Rename Variable</td>
      <td>Fix a typo in a variable name so that future refactoring will remain consisten with naming throughout the repo</td>
      <td><a>https://github.com/benjaminsunliu/ConUMap/pull/79/changes/ecaea101ca9d89aa2922cf1c062ad23156025b5a#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9L39</a></td>
    </tr>
  </tbody>
</table>

# Sprint 3
**TO BE UPDATED**

*For each Sprint, list the commits containing refactoring information. The commit links should point exactly to the lines where the refactoring took place, as shown in the Table below. You should also provide a brief explanation about the reason(s) you performed each refactoring.
The complete list of refactoring types is available at
https://refactoring.com/catalog/
https://refactoring.guru/refactoring/catalog
To keep track of your refactoring activity more effectively, you are advised to tag the commits including refactoring with [Refactoring] prefix in the commit message. Also, make sure that the link opens directly the file and the modified lines involved in the refactoring.
*