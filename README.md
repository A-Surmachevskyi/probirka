# probirka

[Українською](README.uk.md)

Probirka ("test tube" in Ukrainian) is a command-line tool written in Rust.
It is built around one question: I changed some code, so which tests
do I need, and can I trust them?

## Why

- Test suites grow, and running everything on every change gets slow.
- Green tests do not always mean the change was really checked.

## Status

Early work in progress, built in the open, one small release at a time.
The first release reads a repository's history and test reports and shows
where the hot spots are. More will follow.

## License

Apache-2.0
