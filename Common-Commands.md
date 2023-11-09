## Changing build environment

As all of our developers are building and developing on Windows Machines, this guide is mainly Windows centric.

If you want to have go create a Linux executable on Windows:
`go env -w GOOS=linux`

If you want to revert that change:
`go env -w GOOS=windows`

