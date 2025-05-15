## Installation Instructions

> **Note**
>
> If you are using Windows, please install Spark and set environment variables as mentioned [here](https://sparkbyexamples.com/spark/apache-spark-installation-on-windows/) before going through the installation below. You'll need to set the environment variables given [here](https://spark.apache.org/docs/1.6.0/configuration.html#environment-variables).

-   Clone the repository (with all the submodules):

    ```bash
    $ git clone --recurse-submodules https://github.com/RADAR-base/radarpipeline.git
    ```

-   Change the directory to `radarpipeline`:

    ```bash
    $ cd radarpipeline
    ```

-   Checkout the development branch:

    ```bash
    $ git checkout dev
    ```

-   Create a [virtual environment] and activate it. Since Python 3.3+ comes with a built-in module called `venv` that provides similar functionality to virtualenv. This is the most straightforward and often preferred way to create virtual environments without needing to install any extra packages first (e.g. https://docs.python.org/3/library/venv.html).

    -   Create a Python virtual environment

        ```bash
        $ python -m venv env
        ```

    -   Activate the virtual environment:

        On Windows, run:

        ```bash
        $ .\env\Scripts\activate
        ```

        On Linux or MacOS, run:

        ```bash
        $ source ./env/bin/activate
        or 
        $ . ./env/bin/activate
        ```

-   Install the dependencies:

    ```bash
    $ python -m pip install -r requirements.txt
    ```

-   Install the module as a python package by running the command

    ```bash
    $ python -m pip install -e .
    ```

-   To verify the installations, run the following command in the project root directory to run the pipeline:

    ```bash
    $ python .
    ```

-   The pipeline would do a mock run and ingest the data in the `mock-data` directory. You can see some outputs in the CLI and if the project is installed correctly, the mock pipeline would run without errors and save the data to the `output` directory.

## git submodules

The project uses git submodules to fetch additional resources such as the mock data. While cloning the repo for the first time, they are downloaded with the repo, if the `--recurse-submodules` flag is provided to the `git clone` command.

If the submodule needs to be updated, run the following command in the project root directory:

```bash
$ git submodule update --init --recursive
```
