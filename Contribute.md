## Contribute to Gitlab 

If you want to contribute to Gitlab, follow this process:

1. Fork the project
2. Create a feature branch
3. Code
4. Create a pull request

We only accept pull requests if: 

* Your code has proper tests and all tests pass
* Your code can be merged w/o problems 
* We like it :)

## Running specs

To run the specs for Gitlab, you need to do a bit of manual setup.

    cd gitlabhq
    mkdir tmp/tests
    cd tmp/tests
    tar zxvf ../../spec/seed_project.tar.gz

Then you can run the test suite with rake:

    rake spec