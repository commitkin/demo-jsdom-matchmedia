# jsdom matchMedia replay

[Commitkin](https://www.commitkin.com) runs [SocialReins’s scheduling tests](https://github.com/commitkin/demo-socialreins) against the first implementation in [jsdom PR 4483](https://github.com/jsdom/jsdom/pull/4483). This historical demo uses the parent a9029cfca4672f5d8e910b5b33938839a4b326ed on main and the candidate 6edfc1d568e72fb42fff11a7e92365c74610e9e6 on match-media. Both declare 31.0.1.

Each snapshot contains the files from npm pack. We cached the original locked dependencies, ran npm ci --ignore-scripts --offline, and let npm pack --offline run the Wireit generators in linux/amd64 with Node 24.24.0 and npm 11.21.3. We removed only scripts.prepare from each packed manifest so the demo can repack the generated files offline. DEMO.md is outside the npm package.
