# Changelog

## [Unreleased]

- The gem needs Ruby 3.4 or later. Ruby 3.2 and 3.3 are no longer supported.
- The signature of `ArchspecDiagram.render` accepts a `Pathname` for a file or directory, matching Ruby.
- The gem ships the ArchSpec type names its signatures reference so consumers can load them without the development stubs.

- The generated RBS now marks `CLI.usage_error` and `CLI.write_atomically` private as in Ruby.

- Property tests with hegeltest for label escaping and for the node and edge structure of a rendered diagram. They run on Ruby 3.4 and later and skip on older Rubies.
- On Ruby 4.0 the test suite loads bulldogger, so a failure writes its evidence to `tmp/bulldogger/`.
- Each property test stores its failing case under `.hegel/`, keyed by test name, so rerunning a failed test locally replays the same counterexample.
- CI also runs on pushes to the `queue` branch.
- The gem ships RBS signatures in `sig/generated/`, written by rbs-inline from the type comments in `lib/` and checked with Steep in CI.
- The signature of `ArchspecDiagram::CLI.start` takes any `out:` and `err:` that answer `puts` and `write`, such as a `StringIO`, instead of only an `IO`.

## [0.1.0]

First release. `archspec_diagram` draws an `Archspec.rb` as a Mermaid flowchart, in mermaid, markdown or html form.
