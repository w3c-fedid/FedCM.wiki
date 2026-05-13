This is a tracking list of issues the WG labeled as critical open issues during the FPWD process that must be formally addressed before publication of a Candidate Recommendation.

Criteria for a feature to be in core: a second implementation that agrees with the design.
All other features will be considered for an extension (which may be limited to one browser's implementation).

| Issue                                                                                    | [Stage](https://github.com/w3c-fedid/Administration/blob/main/proposals-CG-WG.md) | Proposal | Core FedCM? |
|------------------------------------------------------------------------------------------|:-----:|-------------------------|------|
| Issue 585: [Allow IdP registration and RPs to match on a "type" – IdP Registration](https://github.com/w3c-fedid/FedCM/issues/585) | 1 | [IdP Registration](https://github.com/w3c-fedid/idp-registration) | Yes |
| Issue 587: [Why must SameSite=none?](https://github.com/w3c-fedid/FedCM/issues/587) | 0 | awaiting security discussion | Yes |
| Issue 620: [Make it easier to deploy this at the eTLD+1 for registered IdPs](https://github.com/w3c-fedid/FedCM/issues/620) | 1 | [IdP Registration](https://github.com/w3c-fedid/idp-registration) | Yes |
| Issue 729: [globalObjects should be the top level window, rather than the cross site iframe when Permissions Policy is used](https://github.com/w3c-fedid/FedCM/issues/729) | 0 | potential security issue? | |
| Issue 240: [Users can’t use IdPs outside of the ones enumerated by RPs](https://github.com/w3c-fedid/idp-registration/issues/2) | 1 | [IdP Registration API](https://github.com/w3c-fedid/idp-registration)| No | 


# Issues that are closed/merged

| Issue                                                                                    | [Stage](https://github.com/w3c-fedid/Administration/blob/main/proposals-CG-WG.md) | Proposal | Core FedCM? |
|------------------------------------------------------------------------------------------|:-----:|-------------------------|------|
| Issue 317: [concerns about email in Accounts List](https://github.com/w3c-fedid/FedCM/issues/317) | 1? | [closed as completed](https://github.com/w3c-fedid/FedCM/issues/317) 11 July | Yes |
| Issue 511: [Allow signing in to additional account(s)](https://github.com/w3c-fedid/FedCM/issues/511) | 2 (merged) | [Add Account API](https://github.com/w3c-fedid/active-mode/issues/3) | Yes |
| Issue 488: [Users may be confused after showing intent to sign in but the sign-in is failed](https://github.com/w3c-fedid/FedCM/issues/488) | 2 (merged) |  [Error API](https://github.com/w3c-fedid/FedCM/pull/498) | *TBD* |
| Issue 320: [Why Sec-FedCM-CSRF and not Sec-Fetch-Mode](https://github.com/w3c-fedid/FedCM/issues/320) | 0 | Closed as resolved | |
| Issue 428: [Enforce CORS on the Identity Assertions endpoint](https://github.com/w3c-fedid/FedCM/issues/428) | 2 (merged) | See [PR 547](https://github.com/w3c-fedid/FedCM/pull/547) | Yes |
| Issue 442: [A not-yet logged in IDP has no route to success with this flow – Active Mode](https://github.com/w3c-fedid/FedCM/issues/442) | 2 (merged) | [Active Mode API](https://github.com/w3c-fedid/active-mode/blob/main/README.md) | Yes |
| Issue 467: [Use cases for Cross-Site Cookie Access through Storage Access API after FedCM grant? – SAA Auto-grant](https://github.com/w3c-fedid/FedCM/issues/467) | 2 ([merged into the SAA spec](https://github.com/privacycg/storage-access/pull/206)) | [Storage Access API Auto-grant](https://github.com/explainers-by-googlers/storage-access-for-fedcm) | Yes | 
| Issue 537: [Allow setting IDP login status from same-site subresources](https://github.com/w3c-fedid/FedCM/issues/537) | 2 (merged) | See [PR 538](https://github.com/w3c-fedid/FedCM/pull/538) | Yes |
| Issue 552: [Allow IDPs to use multiple config files within an eTLD+1](https://github.com/w3c-fedid/FedCM/issues/552) | 2 (merged) | [Multiple configURLs API](https://github.com/w3c-fedid/FedCM/pull/667) | Yes | 
| Issue 553: [Allowing IDPs to expose different account lists in different contexts](https://github.com/w3c-fedid/FedCM/issues/553) | 2 (now merged as part of FedCM) | [Account Labels API](https://github.com/w3c-fedid/FedCM/pull/669) | Yes |
| Issue 555: [Allow IdPs to continue and finish the request in a popup window – Continuation API](https://github.com/w3c-fedid/FedCM/issues/555) | 2 (merged) | [Continuation API](https://github.com/w3c-fedid/custom-requests/issues/1) | Yes |
| Issue 556: [Passing arbitrary parameters to the ID assertion endpoint](https://github.com/w3c-fedid/FedCM/issues/556) | 2 (merged) | [Params API](https://github.com/w3c-fedid/FedCM/pull/498) | Yes |
| Issue 578: [Allow IdPs to return JSON objects rather than Strings back to RPs](https://github.com/w3c-fedid/FedCM/issues/578) | [Fixed and merged with PR 771](https://github.com/w3c-fedid/FedCM/pull/771)| awaiting proposal | Yes |
| Issue 609: [Spec says we send SameSite=Strict cookies](https://github.com/w3c-fedid/FedCM/issues/609) | 0 | Closed | Yes |
| Issue 616: [Once params are merged into the spec, deprecate the nonce parameter](https://github.com/w3c-fedid/FedCM/issues/616) | 0 | Mark this as deprecated to be removed later -- closed with <https://github.com/w3c-fedid/FedCM/pull/768> | Yes |
| Issue 618: [Support chained authentication flows before reducing heuristics and classifications/lists in navigational tracking mitigations](https://github.com/w3c-fedid/FedCM/issues/618) | 0 | Closed as not planned | Yes |
| Issue 626: [PP/TOS requirements are different from auto reauthentication](https://github.com/w3c-fedid/FedCM/issues/626) | 0 | [Closed](https://github.com/w3c-fedid/FedCM/pull/526) | Yes |
| Issue 700: [Tracking through IDP with individualized account and client_metadata endpoints](https://github.com/w3c-fedid/FedCM/issues/700) | | [closed as completed] | Yes|


# Not in Core FedCM nor required for CR

| Issue                                                                                    | [Stage](https://github.com/w3c-fedid/Administration/blob/main/proposals-CG-WG.md) | Proposal | Core FedCM? |
|------------------------------------------------------------------------------------------|:-----:|-------------------------|------|
| Issue 319: [Allow multiple IDPs to be used](https://github.com/w3c-fedid/FedCM/issues/319) | 2 | [Multi-IdP API](https://github.com/w3c-fedid/multi-idp) [issue 5](https://github.com/w3c-fedid/multi-idp/issues/5)| Yes | 
| Issue 407: [[Context API] - Authz / relation to ability to specify scope](https://github.com/w3c-fedid/FedCM/issues/407) | 2? | proposed non-CR blocking | Yes |
| Issue 559: [Allow RPs to selectively request attributes of the user’s profile](https://github.com/w3c-fedid/FedCM/issues/559) | (now merged as part of FedCM) | [Fields API](https://github.com/w3c-fedid/FedCM/pull/668) | No |
| Issue 517: [Allow user agents to use "Connected Accounts Set" with flexibility](https://github.com/w3c-fedid/FedCM/issues/517) | 2? | [3PC Relaxation](https://github.com/w3c-fedid/FedCM/pull/523) | No | 
| Issue 352: [Share performance measurement with IDP](https://github.com/w3c-fedid/FedCM/issues/352) | 2? | [Metrics API](https://github.com/w3c-fedid/FedCM/issues/352#issue-1386737182) | No | 
| Issue 441: [The IDP has to support additional infrastructure to support FedCM](https://github.com/w3c-fedid/FedCM/issues/441) | 1 | [Lightweight API](https://github.com/fedidcg/LightweightFedCM) | No :-( |
| Issue 677 [IdP Blindness: User Info VCs](https://github.com/w3c-fedid/delegation/issues/1) | 1 | [Delegation-oriented FedCM](https://github.com/w3c-fedid/delegation-oriented) | No |
| Issue 599: [OAuth profile for FedCM](https://github.com/w3c-fedid/FedCM/issues/599) | 0 | Not expected to be part of the spec; identifies gaps that would result in OAuth not being useful in a FedCM flow | No |
| Issue 625: [Returning accounts go first in getUserInfo](https://github.com/w3c-fedid/FedCM/issues/625) | 0 |  | No |
| Issue 627: [Add webdriver command to open PP/TOS](https://github.com/w3c-fedid/FedCM/issues/627) | 0 | This will be handled in an extension | No |