# buildpack-null

Heroku null buildpack. Used as a placeholder `--buildpack` argument during
`heroku apps:create` before the real buildpacks are added.

Does nothing. Satisfies the Heroku buildpack interface and exits 0.

## Usage

```
heroku apps:create <app> --buildpack https://github.com/CognyHub/buildpack-null
```
