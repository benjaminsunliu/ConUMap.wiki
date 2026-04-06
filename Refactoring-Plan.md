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
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/78/changes/4bf5f4ef2e6d0d0f93f68f9f6055fa1e4b9e50df#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3R6-R25">Change</a> (Line 6) & <a href="https://github.com/benjaminsunliu/ConUMap/pull/78/changes/4bf5f4ef2e6d0d0f93f68f9f6055fa1e4b9e50df#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3R24-R25">Usage</a> (Line 24)</td>
    </tr>
    <tr>
      <td>Rename Variable</td>
      <td>Variable names such as <code>g</code> are unreadable and require extra effort to understand. Renaming it to gestureState makes it more obvious</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/78/changes/2adf4fee4f893061ffea2bb8aceb430d284344fb#diff-7ea12ea135ab01b0860de25c2f4bfaa34b0f1ce810564cdfee4a9d50b51dbc64R61-R67">Change</a> (lines 61-67 <code>building-info-popup.tsx</code>)</td>
    </tr>
    <tr>
      <td>Function Caching</td>
      <td>To reduce the number of recomputations of functions, we moved them to useCallbacks</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/78/changes/9e32500260b08a4a9703395ff1a708e24368f333#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3R32-R46">Change</a> (Lines 32, 41, 63). <a href="https://react.dev/reference/react/useCallback"> <code>useCallback</code></a> hook lets us cache a function definition between re-renders</td>
    </tr>
    <tr>
      <td>Move Definition</td>
      <td>Two heavily used type definitions that were placed in a component file were moved to our type definition file for easier maintainability</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/75/changes/e203b06b783d3d30b63fb42e160eea45c3dfd68a#diff-1fb0bd88d9814781ebdb836523b95a960d2effd768f7f338d82c60708c1c717dR16-R21">Extraction</a> (Lines 16-21 of <code>mapTypes.ts</code>) & <a href="https://github.com/benjaminsunliu/ConUMap/pull/75/changes/e203b06b783d3d30b63fb42e160eea45c3dfd68a#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3L109-L115">Removal</a> (Lines 109-114 of <code>map-viewer.tsx</code>)</td>
    </tr>
    <tr>
      <td>Dead Code</td>
      <td>Removing unused imports helps keep the code readable</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/79/changes/138b89a96c4373e67dbce65517d103535b3034e8#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9L2">Change</a> (Line 2)</td>
    </tr>
    <tr>
      <td>Change value to reference</td>
      <td>To unify styles across our app so changes only need to be made in a single location</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/79/changes/39d6f4442bb655be402f5f3b0c67d474bf3b318d#diff-e266bec56ac932c8c0a110dbe572b7552bf0ca146d5033572074018d1b61033a">Extraction</a> (Lines 44-49 & 90-95 of <code>theme.ts</code>) & <a href="https://github.com/benjaminsunliu/ConUMap/pull/79/changes/39d6f4442bb655be402f5f3b0c67d474bf3b318d#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9L33-L40">Removal</a> (Lines 33-39 of <code>campus-toggle.tsx</code>)</td>
    </tr>
    <tr>
      <td>Rename Variable</td>
      <td>Fix a typo in a variable name so that future refactoring will remain consistent with naming throughout the repo</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/79/changes/ecaea101ca9d89aa2922cf1c062ad23156025b5a#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9L39">Change</a> (Lines 39, 41, 45, 47 of <code>campus-toggle.tsx</code>)</td>
    </tr>
  </tbody>
</table>

# Sprint 3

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
      <td>Implement Testing Pattern</td>
      <td>Changed tests to adopt the <a href="https://automationpanda.com/2020/07/07/arrange-act-assert-a-pattern-for-writing-good-tests/#the-pattern" target="_blank">Arrange Act Assert pattern</a> for unit tests</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/81/changes/0c894c216caa824e9e7c03b0a1e5a97337bfbc54#diff-39ea860face432d7f577e6b427dd59a75472b530781b74142e89f5526d1e9e5dR22">Change</a> (Lines 8-25 of <code>highlight-user-building.test.ts</code>), <br/>
      Example:
      <ul>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/81/changes/0c894c216caa824e9e7c03b0a1e5a97337bfbc54#diff-39ea860face432d7f577e6b427dd59a75472b530781b74142e89f5526d1e9e5dR17-R20">Arrange</a></li>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/81/changes/0c894c216caa824e9e7c03b0a1e5a97337bfbc54#diff-39ea860face432d7f577e6b427dd59a75472b530781b74142e89f5526d1e9e5dR22">Act</a></li>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/81/changes/0c894c216caa824e9e7c03b0a1e5a97337bfbc54#diff-39ea860face432d7f577e6b427dd59a75472b530781b74142e89f5526d1e9e5dR24">Assert</a></li>
      </ul>
      </td>
    </tr>
    <tr>
      <td>Remove Dead Code</td>
      <td>Removed unused test setup and teardown to increase readability and performance</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/81/changes/fbf581982c46f775b3034d0a7ee98d3cfaf087e9#diff-a96fb4e3f92ad33aee97530c00f97c7b977a1760dd6e9bd6aaf430be6126c61dL353-L360">Change</a> (Lines 353-360 of <code>map-viewer.test.js</code>): Remove mocking time for tests of polygons on map</td>
    </tr>
    <tr>
      <td>Move Definition</td>
      <td>Moved the definition of getBuildingPolygons to a util file to be used in other parts of the code instead of just in tests</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/81/changes/9ec1b5572c7776a50911ad35c3b0c7370efe1bef#diff-5b029b62a6d748ecf2fbe8a9227047656989a0aa1ffd061d338617e66db5fe6bR1-R26">Extraction</a> (all of <code>getBuildingPolygons.ts</code>) & <a href="https://github.com/benjaminsunliu/ConUMap/pull/81/changes/9ec1b5572c7776a50911ad35c3b0c7370efe1bef#diff-a96fb4e3f92ad33aee97530c00f97c7b977a1760dd6e9bd6aaf430be6126c61dL45-L70">Removal</a> (Lines 45-70 of <code>map-viewer.test.js</code>)</td>
    </tr>
    <tr>
      <td>Remove Duplicate Code</td>
      <td>Replaced code that duplicated a function in the same file</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/98/changes/fff7918a574af573ab14390c25c4eccf67a972dd#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3L250-R250">Change</a> (Line 250 of <code>map-viewer.tsx</code>) & <a href="https://github.com/benjaminsunliu/ConUMap/blob/fff7918a574af573ab14390c25c4eccf67a972dd/components/map/map-viewer.tsx#L73-L77">Existing Code</a> (Lines 73-77 of <code>mapT-viewer.tsx</code>)</td>
    </tr>
    <tr>
      <td>Improve Performance</td>
      <td>Memoized functions to improve performance</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/98/changes/93c3836dbb5f9a93bc9cc46e61947d9013170062#diff-fb1797de82e6333056902a7ea7a97bbff99ec4deac24c00692418b599d91e8f8R39">Change </a>(Lines 39, 54, 58, 62, 67, 72, 78, etc. of <code>building-selection.tsx</code>) <br/>
      Example: <a href="https://react.dev/reference/react/useCallback"> <code>useCallback</code></a> hook lets us cache a function definition between re-renders</td>
    </tr>
    <tr>
      <td>Move Definition</td>
      <td>Moved type definition to type file to be used in many places</td>
      <td>
      <a href="https://github.com/benjaminsunliu/ConUMap/pull/98/changes/b14454e2c4ca24505cf6a664de4262449808e638#diff-41d1e2e3dc31aa1ec4eeb42f492f9843ea7781c3d2ce2260a9ebcb9f8632a63dR1-R8">Extraction</a> (all of <code>buildingTypes.ts</code>) & 
      <a href="https://github.com/benjaminsunliu/ConUMap/pull/98/changes/b14454e2c4ca24505cf6a664de4262449808e638#diff-fb1797de82e6333056902a7ea7a97bbff99ec4deac24c00692418b599d91e8f8L8-L15">Removal</a> (Lines 8-15 of <code>building-selection.tsx</code>)</td>
    </tr>
  </tbody>
</table>

# Sprint 4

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
    <td>Replace Inline Code with Function Call</td>
    <td>Replaced usage of <code>replace</code> with <code>replaceAll</code> when using the global regex flag to ensure correct global replacements</td>
    <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/BASE..4edee4c5e9307d29398181f122a621dc4d267bd5#diff-7ea12ea135ab01b0860de25c2f4bfaa34b0f1ce810564cdfee4a9d50b51dbc64L148-R150">Change</a> (Lines 148-150 of <code>building-info-popup.tsx</code>)</td>
  </tr>
  <tr>
    <td>Restrict Modification Permissions to Component Props</td>
    <td>Added readonly to component props to prevent unintended mutation and improve code safety</td>
    <td>
      <ul>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/BASE..4edee4c5e9307d29398181f122a621dc4d267bd5#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9R35">CampusToggle Component</a> (line 35)</li>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/BASE..4edee4c5e9307d29398181f122a621dc4d267bd5#diff-a23667b8e4c0693d2d0395ce2bae38d13a641f031fda3d041619e725f4492a3eR16">LocationModal Component</a>(Line 16)</li>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/BASE..4edee4c5e9307d29398181f122a621dc4d267bd5#diff-190c0e1d534f243d67a3d53e377d400f684e85155e9f2040dd792a4278a5de48R15">IconSymbol (IOS) Component</a> (Line 15)</li>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/BASE..4edee4c5e9307d29398181f122a621dc4d267bd5#diff-93956349bec42ed2d3c55ea64ce687e76781df6fb512ff87a832ef07ebc065dcR41">IconSymbol Component</a> (Line 41)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Incomplete Library Type Definition</td>
    <td>Added type declarations for previously untyped modules to improve type safety and maintainability</td>
    <td>
      <ul>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/876129476c033fe18757e655d5b2eaf0b19bbdb8#diff-9efb80932fa01dbeb52d8a75aa0ecaa1cfbab21ae8cbee7fec50c68b2e3284a4R3"><code>react-native-switch-selector</code> module</a> (all of <code>react-native-switch-selector.d.ts</code>)</li>
        <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/876129476c033fe18757e655d5b2eaf0b19bbdb8#diff-98f0d704b0e4df307f4d90213bc415ce208d333a4b000524a8426ca733dd35a2R1">png modules</a> (all of <code>types.d.ts</code>)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Remove Dead Code</td>
    <td>Removed an unnecessary theme provider wrapper to simplify component hierarchy</td>
    <td>
      <a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/7d48a0536ef94b1fc6412091e7b6a34d3a4df967#diff-a297596ca5a79abd3db7509592a07106f1c27c02ee55895a4dee8bcce9f7da57L17">Change</a> (Line 17 of <code>_layout.tsx</code>) &
      <a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/7d48a0536ef94b1fc6412091e7b6a34d3a4df967#r2875183163">Justification</a>
    </td>
  </tr>
  <tr>
    <td>Remove Duplication</td>
    <td>Simplified the useColorScheme hook implementation to reduce unnecessary usage of <code>?? "light"</code> in multiple places</td>
    <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/493f6ddb0119cf2c69ac7bb85eb56408ba7b7494#diff-501fc4d7c71de5e2fc8392c3a7bc5f5edf7c806919b8174acd383d0ee7576086L1-R6">Wrap useColorScheme</a> (all of <code>use-color-scheme.ts</code>) to simplify code such as <a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/493f6ddb0119cf2c69ac7bb85eb56408ba7b7494#diff-fb1797de82e6333056902a7ea7a97bbff99ec4deac24c00692418b599d91e8f8L23-R23">this</a> (Line 23 of <code>building-selection.tsx</code>)</td>
  </tr>
  <tr>
    <td>Rename/Retype Variable</td>
    <td>Renamed magic constants (LOY and SGW) and replaced them with an enum Campus to improve readability and maintainability</td>
    <td>
      <a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/76971a6ba7c9e998ae61bd6c77831c5d8a7a93d6#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9L18">Addition of Enum</a> (Lines 14-17 of <code>campus-toggle.tsx</code>) &
      <a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/76971a6ba7c9e998ae61bd6c77831c5d8a7a93d6#diff-5d6ac7afaea6ba21f6ef258ae43119b27084bb1a4b80d95380e1b032b82879b9R76">Example Usage</a> (Line 76 of <code>campus-toggle.tsx</code>)
    </td>
  </tr>
  <tr>
    <td>Redistribution of Building Data</td>
    <td>Merge different building information and divide buildings into files for easier maintainability and searchability of data</td>
    <td>
      Extraction of data merge logic to a script: <a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/3870e0b3203362d15df28f6dbf257e79bcd1bca0#diff-6dc4d7d314d4b2eb123c3c9df370aa0224e2b80416dd43a6a1eb0367e1823632R21">Addition</a> (all of <code>building-aggregation.ts</code>), <a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/3870e0b3203362d15df28f6dbf257e79bcd1bca0#diff-c364cd27c8b468a3875bda1341ed1e2e9c7856649f05b42b46a31a6a160f5c3cL4">Removal</a> (all of <code>mapData.ts</code>). <a href="https://github.com/benjaminsunliu/ConUMap/pull/100/changes/3870e0b3203362d15df28f6dbf257e79bcd1bca0">New data under <code>data/buildings/&lt;building_code&gt;.json</code></a>
    </td>
  </tr>
  <tr>
    <td>Remove Dead Code</td>
    <td>Removed unnecessary tests that did not provide additional coverage or value</td>
    <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/100/files#diff-a96fb4e3f92ad33aee97530c00f97c7b977a1760dd6e9bd6aaf430be6126c61dL258-L289">Removal due to addressed</a> (Lines 258-289 of <code>map-viewer.test.js</code>) : <a href="https://github.com/benjaminsunliu/ConUMap/pull/100#discussion_r2814141129">comment</a></td>
  </tr>
  <tr>
    <td>Function Extraction</td>
    <td>Extract current building prioritization of current building logic into its own function</td>
    <td>
    <a href="https://github.com/benjaminsunliu/ConUMap/pull/115/changes/6a2c6d513a5e742dc45e2c4e77dcf8bfdbed8a17#diff-fb1797de82e6333056902a7ea7a97bbff99ec4deac24c00692418b599d91e8f8L49-L58">Removal</a> (Lines 49-58 of <code>building-selection.tsx</code>) |
    <a href="https://github.com/benjaminsunliu/ConUMap/pull/115/changes/6a2c6d513a5e742dc45e2c4e77dcf8bfdbed8a17#diff-fb1797de82e6333056902a7ea7a97bbff99ec4deac24c00692418b599d91e8f8R22-R38">Extraction</a> (Lines 22-39 of <code>building-selection.tsx</code>)
    </td>
  </tr>
  <tr>
    <td>Class (React Component) Extraction</td>
    <td>Extracted popup to create a generic popup component to be able to reuse. A component is equivalent to a class in the react framework</td>
    <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/101/changes#diff-46659e1a450786848fa03810db12c75355b89b5fb52ab6968585e0e4fbf2a25fR23">Change (all of <code>popup.tsx</code>)</a> & Usages Examples:
    <ul>
      <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/101/changes#diff-8f2854bc5b227684a6db53b203cc26d0a4db17342b5b5e73dfd9ccd8c87e9845R83">Routes Information Popup</a> (Line 83 of <code>routes-info-popup.tsx</code>)</li>
      <li><a href="https://github.com/benjaminsunliu/ConUMap/pull/101/changes#diff-7ea12ea135ab01b0860de25c2f4bfaa34b0f1ce810564cdfee4a9d50b51dbc64R116">Building Information Popup</a> (Line 116 of <code>building-info-popup.tsx</code>)</li>
    </ul>
    </td>
  </tr>
  <tr>
    <td>Remove Duplicate Code</td>
    <td>Removed leftover duplicate style sheet from generic popup extraction</td>
    <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/101/changes#diff-7ea12ea135ab01b0860de25c2f4bfaa34b0f1ce810564cdfee4a9d50b51dbc64L287">Removal</a> (Lines 287-306 of <code>building-info-popup.tsx</code>) due to extraction to <a href="https://github.com/benjaminsunliu/ConUMap/pull/101/changes#diff-46659e1a450786848fa03810db12c75355b89b5fb52ab6968585e0e4fbf2a25fR114">General Info Popup</a></td>
  </tr>
  <tr>
    <td>Extract Type</td>
    <td>Extracted type definition to seperate file to be reused in other places if needed</td>
    <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/101/changes#diff-41d1e2e3dc31aa1ec4eeb42f492f9843ea7781c3d2ce2260a9ebcb9f8632a63dR10">Change</a> (Line 10 of <code>buildingTypes.ts</code>, was originally defined in <code>routes-info-popup.tsx</code>)</td>
  </tr>
  <tr>
    <td>Remove Dead Code</td>
    <td>Removed unused imports of Scrollview</td>
    <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/101/changes/1347858bde4d0e999c9eb1da97a1c96fb69bc26c#diff-7ea12ea135ab01b0860de25c2f4bfaa34b0f1ce810564cdfee4a9d50b51dbc64L6">Change</a> (Line 6 and 5 of <code>building-info-popup.tsx</code> and <code>routes-info-popup.tsx</code> respectively)</td>
  </tr>
</tbody>
</table>

# Sprint 5
**Update in progress**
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
      <td>Rename Variable</td>
      <td>Several local variables (r, durSecs, stepDurSecs, td) were lengthened for clarity within the normalizeRoute method. </td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/commit/501465b05da8868a81f03ca1314fb94bf1df206e#diff-e7b161ea7e27ad89691b7add8686d83a5d9006d6cc3231ca2550aff9ef50a0fbR196-R204">Change</a> (Lines 197, 198, 201, 204) of <code>directions.ts</code>.</td>
    </tr>
    <tr>
      <td>Replace Loop with Pipeline</td>
      <td>Instead of manually indexing the results to build the final object, this was replaced with a functional transformation.</td>
      <td><a href="The manual indexing of results to build the final object was replaced with a functional transformation.">Change</a> (Lines 447-449).  in <code>directions.ts</code></td>
    </tr>
    <tr>
      <td>Extract Class</td>
      <td>The logic for API interaction and request construction was moved out of the global function into a dedicated class structure. The abstract class GoogleRoutesStrategy now encapsulates the buildRequestBody and fetch logic that was previously inline in the main function. The RouteStrategy interface encapsulates the fetch logic.</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/commit/501465b05da8868a81f03ca1314fb94bf1df206e#diff-e7b161ea7e27ad89691b7add8686d83a5d9006d6cc3231ca2550aff9ef50a0fbR297">Extraction</a> (Lines 290-292, 297-318, 320-374) of <code>directions.ts</code></td>
    </tr>
    <tr>
      <td>Move Function</td>
      <td>The internal logic of the old fetchDirections was moved into the fetch method of the strategy classes</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/commit/501465b05da8868a81f03ca1314fb94bf1df206e#diff-e7b161ea7e27ad89691b7add8686d83a5d9006d6cc3231ca2550aff9ef50a0fbR419-R426">Change</a> (Line 425) of <code>directions.ts</code></td>
    </tr>
    <tr>
    <tr>
      <td>Replace Constructor with Factory</td>
      <td>Different transportation modes were found using a lookup (MODE_MAP). This has been replaced by a RouteStrategy interface and several concrete implementations (WalkingRouteStrategy, TransitRouteStrategy, etc.), which are created using a RouteStrategyFactory.</td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/139/changes#diff-e7b161ea7e27ad89691b7add8686d83a5d9006d6cc3231ca2550aff9ef50a0fbR376-R400">Strategy Classes</a> (Lines 376-400) and <a href=https://github.com/benjaminsunliu/ConUMap/pull/139/changes#diff-e7b161ea7e27ad89691b7add8686d83a5d9006d6cc3231ca2550aff9ef50a0fbR403-R415>Factory</a> (Line 403) of <code>directions.ts</code></td>
    </tr>
  </tbody>
</table>


# Sprint 6
**Update in progress**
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
      <td>Move Hardcoded Colors to Themes file</td>
      <td> Some colors used for the indoor navigation view and path were hardcoded. A suggestion was made through a comment from <a href="https://github.com/benjaminsunliu/ConUMap/pull/198">PR #198</a> to move these color values into the <code>theme.ts</code> file. This improves maintainability, consistency, and makes it easier to update styling across the application. </td>
      <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/198/changes/58d593e3245454faaf46cb238373f0308f150d45">Commit</a> <code>theme.ts</code>.
      </td>
    </tr>
    <tr>
      <td>Rename variables related to floor switching</td>
        <td> When the indoor navigation UI was initially designed, next and prev buttons were intended for steps of indoor navigation, but was changed to allow viewing different floors. The remark was made through a comment from <a href="https://github.com/benjaminsunliu/ConUMap/pull/198">PR #198</a> to rename the related variables so that their names accurately reflect their updated responsibility. 
        This improves code readability and reduces potential confusion for future developers.</td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/198/changes/1fac1c29ecce5168ca44b650c337fe5421075138">Commit</a> <code>[buildingCode].tsx</code>.
      </td>
    </tr>
    <tr>
      <td>Extract magic values to named constants</td>
        <td> Angle threshold values used to determine navigation instructions were extracted into named constants to improve readability and maintainability. <a href="https://github.com/benjaminsunliu/ConUMap/pull/200">PR #200</a></td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/200/changes/a5c8d06536f90e99499c00c0fa45cdbf939526da#diff-32bf30937c1d46d11a3a0cc14038d7110e84c334457018bf81f187d4567b8967">Commit</a> <code>indoorStepInstructions.ts</code>.
      </td>
    </tr>
    <tr>
      <td>Replace hardcoded edge-type strings with constants</td>
        <td> Hardcoded string literals representing edge types were replaced with a typed constant to improve type safety and prevent typos. <a href="https://github.com/benjaminsunliu/ConUMap/pull/200">PR #200</a></td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/200/changes/a5c8d06536f90e99499c00c0fa45cdbf939526da#diff-32bf30937c1d46d11a3a0cc14038d7110e84c334457018bf81f187d4567b8967">Commit</a> <code>indoorStepInstructions.ts</code>.
      </td>
    </tr>
    <tr>
      <td>Refactor Indoor Next/Prev Buttons to use Command Pattern</td>
        <td> Refactored the indoor Next/Prev buttons to use a command-style pattern so the same controls can switch between floor navigation and step navigation without coupling the UI to mode-specific logic. The screen now creates mode-specific command objects, while the control component simply renders and executes them. <a href="https://github.com/benjaminsunliu/ConUMap/pull/216">PR #216</a></td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/commit/d1fb6d0b3ac45212c43c18454dc756e61dc53739#diff-5e98260f84b45d25705c90e21987bebd6df63d6f3b31d57bc807960ce038dd6b">Commit</a> <code>indoorNavigationCommand.ts</code>.
      </td>
    </tr>
    <tr>
      <td>Extract Function</td>
        <td> Extracted common logic for navigation into <code>navigate</code> function. This function is then called in <code>navigateToBuilding</code> and the new funciton <code>navigateToPOI</code> <a href="https://github.com/benjaminsunliu/ConUMap/pull/197">PR #197</a></td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/197/changes/097b58cd24413ed89ef210f20e64b56e6515604c#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3R522">Commit</a> <code>(Lines 522-543, 559, 570) map-viewer.tsx</code>.
      </td>
    </tr>
    <tr>
      <td>Change Function Declaration</td>
        <td> Changed the function signature of focusBuilding to go from a BuildingInfo object to a pair of coordinate. This was to make it more generic and so that it could be reused for POI as well as Buildings.<a href="https://github.com/benjaminsunliu/ConUMap/pull/197">PR #197</a></td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/197/changes/097b58cd24413ed89ef210f20e64b56e6515604c#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3R345">Commit</a> <code>(Lines 345, 375, 416, 672) map-viewer.tsx</code>.
      </td>
    </tr>
    <tr>
      <td>Extract Function</td>
        <td> Extracted all pre routings steps such as clearing variables and animations to a seperate function so it can be used in routing for POI and Buildings<a href="https://github.com/benjaminsunliu/ConUMap/pull/197">PR #197</a></td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/197/changes/0fd59e2a5378c1037e6e7f3477db8ed925fdbdea#diff-926e9922061ae67c55d48f851a644c1a4b1be787d0608175d5bfc2cc84ece7a3R428">Commit</a> <code>(Lines 429-441, 417, 425) map-viewer.tsx</code>.
      </td>
    </tr>
    <tr>
      <td>Move function/component definition</td>
        <td> Moved the definition of functions responsible for rendering the indoor POI markers to a separate file for separations of concern and as a pre-step to the factory pattern refactoring</td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/218/changes/de45a1a229657d4a98bd940b6fa4991a0c3abe4c#diff-1669fd2df55308b826890e11ee2a63a2a1433756e6014354e49ccae9ec572626L242">Commit</a> <code>map-viewer.tsx</code> (Lines 242-472) moved to <code>indoor-marker.tsx</code>.
      </td>
    </tr>
    <tr>
      <td>Replace manual rendering with Factory Method</td>
        <td> The previous way of rendering the different POI markers tried to render all of them at once and only kept the ones that succeeded. This could be improved and so we decided to use a variation of the factory method to slightly improve it. See Architecture for more details</td>
        <td><a href="https://github.com/benjaminsunliu/ConUMap/pull/218/changes/8228c7e0f32bb1453b997defb7560aff46ab1272#diff-1669fd2df55308b826890e11ee2a63a2a1433756e6014354e49ccae9ec572626R53">Commit</a> <code>building-floor.tsx</code> (Lines 53) Factory Used </br> <code>default-poi-marker.tsx</code> and <code>default-marker-factory.tsx</code> added to implement the factory pattern.
      </td>
    </tr>

  </tbody>
</table>

**TO BE UPDATED**

\*For each Sprint, list the commits containing refactoring information. The commit links should point exactly to the lines where the refactoring took place, as shown in the Table below. You should also provide a brief explanation about the reason(s) you performed each refactoring.
The complete list of refactoring types is available at
https://refactoring.com/catalog/
https://refactoring.guru/refactoring/catalog
To keep track of your refactoring activity more effectively, you are advised to tag the commits including refactoring with [Refactoring] prefix in the commit message. Also, make sure that the link opens directly the file and the modified lines involved in the refactoring.
