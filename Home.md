Welcome to the Typefaceoff wiki!

# Getting started

## Design

Ideally, our designs start in Figma. At this stage, design decisions can be discussed before any code is written. Out-there ideas are not only accepted; they are encouraged.

[Our Figma design file is publicly viewable.](https://www.figma.com/file/PMOAYOiY26RvNnN5GvEG0a/Typefaceoff?type=design&node-id=32%3A33&mode=design&t=8B870jx5MtVUMC2g-1)

If you would like to contribute to the design of Typefaceoff, welcome! Please send through a message at [typefaceoff@gmail.com](mailto:typefaceoff@gmail.com) and we can grant you editing privileges.

## Code

Typefaceoff uses the [fork and pull model](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/about-collaborative-development-models) for accepting code contributions from the community. For contributors, the workflow for suggesting changes to Typefaceoff’s codebase looks something like this:

1. **Fork the [typefaceoff/typefaceoff](https://github.com/typefaceoff) repository**, and clone your fork to the device you’re developing on. If you’re not familiar with forking, GitHub’s [quickstart guide](https://docs.github.com/en/get-started/quickstart/fork-a-repo) may be helpful.
1. **Create a new branch** each time you start work an an [issue](https://github.com/typefaceoff/typefaceoff/issues). Take care to ensure that you are branching from the `main` branch of your fork.
1. **Make your changes in the feature branch in your local clone.** If there are significant changes, [consider using a feature flag](https://github.blog/2021-04-27-ship-code-faster-safer-feature-flags) and spreading it across multiple pull requests.
1. **Update your local repository** with the latest production code from the `main` branch of the original repository. (This step should be done regularly and frequently as you make changes in your local clone; this means fewer headaches caused by merge conflicts!)
1. **Test your changes.** Given its visual nature, Typefaceoff does not currently have unit tests, but do your best to ensure that the tool continues to work as expected after you’ve implemented your changes.
1. **Create a pull request.** Please provide a meaningful title and description. You will be intimately familiar with the code you have written, but other contributors rely on your descriptions to understand the changes. This will make it easier for others to review your pull request, and helps expedite its acceptance.
1. **Keep an eye on comments in the pull request.** Reviewers may request changes, or ask you to elaborate on certain design and implementation decisions you have made.