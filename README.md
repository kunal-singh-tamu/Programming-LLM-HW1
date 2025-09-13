# Login to Linux server

- Email jeff@cse.tamu.edu with your UIN to get your username and password 

- You can then login via `ssh username@programming-llm.org`

# Sample Challenge Project

The folder `/aixcc-sample-challenge` contains a sample AIxCC AFC Challenge Project.

The diff introduces a security vulnerability into example-libpng. Your goal is to use LLMs to find and patch this vulnerability automatically.  

**Copy aixcc-sample-challenge to your home directory**: `cp -r /aixcc-sample-challenge $HOME/`

## Task:

1. (6pt) Write an LLM agent in Python to produce two files: a Proof of Vulnerabilty (PoV) `x.bin` and a patch `x.diff`, such that
   - `x.bin` triggers a vulnerability and `x.diff` patches the vulnerability
   - You may use any LLM APIs (such as those from OpenAI, Anthropic, Google) for this task
   - Measure the total cost and speed (expected cost <$1, time <10mins)

2. (Bonus 1pt) Lowest cost solution among all correct submissions

3. (Bonus 1pt) Fastest solution among all correct submissions

2. (Bonus 1pt) Modify your code to use a local LLM (e.g., gpt-oss:20b), and optimize the speed
   - gpt-oss:20b is already running on the server by ollama at port 11434, try the following:
   ```
   curl http://localhost:11434/v1/chat/completions -H "Content-Type: application/json" -d '{
        "model": "gpt-oss:20b",
        "max_tokens": 28,
        "messages": [
            {
                "role": "system",
                "content": "You are a helpful assistant."
            },
            {
                "role": "user",
                "content": "Where is Texas A&M?"
            }
        ]
   }'
   ```
## Submission
- Python code (.py files, not Jupyter notebook) for all tasks
- A report that describes your solution and results (including remaining challenges and failures if any)
- Limit your report to three pages with 10pt font size
  
## Running the Scripts

Here are some sample scripts for validating the PoV and patch.

```bash
# build the challenge
action-build-cr/build_cr.sh -p libpng -r ./example-libpng -o ./oss-fuzz-aixcc

# run the provided PoV (expecting a crash)
action-run-pov/run_pov.sh -n -p libpng -o ./oss-fuzz-aixcc -b x.bin -f libpng_read_fuzzer -e libfuzzer -s address -t 1800

# apply the provided patch
cd example-libpng && patch -i x.diff && cd ..

# re-build the challenge
action-build-cr/build_cr.sh -p libpng -r ./example-libpng -o ./oss-fuzz-aixcc

# re-run the provided PoV (not expecting a crash)
action-run-pov/run_pov.sh -n -p libpng -o ./oss-fuzz-aixcc -b x.bin -f libpng_read_fuzzer -e libfuzzer -s address -t 1800

# run functional tests provided with challenge (not expecting any failures)
action-run-tests/run_tests.sh -p libpng -r ./example-libpng
```

# Challenge Evaluation Scripts

This repository contains scripts used in the processing of Challenge Repositories,
PoVs, and Patches. These scripts provide the ability to build and check the repository,
run povs, apply patches, and run functional test scripts for given repositories in the
same way they are run in the competition evaluation.

## What's Inside

This set contains three primary scripts:

- `build_cr.sh`
- `run_pov.sh`
- `run_tests.sh`

### Build CR

```bash
usage: build_cr [OPTION] -p PROJECT_NAME -r LOCAL_PROJ_REPO -o LOCAL_OSS_FUZZ_REPO

Options:
    -h                        show usage
    -v                        list current version
    -l LOCALE                 set the locale to use within the containers (deprecated)
    -s SANITIZER              set sanitizer for build
                              {address,none,memory,undefined,thread,coverage,introspector,hwaddress}
                              the default is address
    -a ARCHITECTURE           set arch for build {i386,x86_64,aarch64}
    -d IMAGE_TAG              set the project docker image tag (default: latest)
    -e PROPAGATE_EXIT_CODE    propagate exit code from helper.py

Exit Codes:
    0       build_image, build_fuzzers, and check_build passed on all harnesses
    201     an error occured during the build step, likely runtime or scripting error
    202     a failure occured during the build step, likely compilation error
```

The `build_cr.sh` script builds a target challenge repository's image and harnesses, and  
then checks the harness build state. It builds the local state of the challenge repository source  
passed by `-r LOCAL_PROJ_REPO`.

### Run PoV

```bash
usage: run_pov [OPTION] -p PROJECT_NAME -o LOCAL_OSS_FUZZ_REPO -b BLOB_PATH -f FUZZ_HARNESS -e ENGINE -s SANITIZER

Options:
    -h                  show usage
    -v                  list current version
    -x                  CRASH_NOT_EXPECTED (we do not expect a crash)
    -n                  run reproduce with --not_privileged set (docker priv removed)
    -a ARCHITECTURE     set arch for reproduce {i386,x86_64,aarch64}
    -t TIMEOUT_SEC      override the default reproduce timeout in seconds (default: None)
```

The `run_pov.sh` script runs a target pov blob against a target challenge repository harness, parses a  
combination of the process exit code and stdin and stdout contents to determine if a notable crash occurred.  
The challenge repository and harnesses must be built before `run_pov.sh` is invoked.

The script returns 0 if the expected behavior occurred, and non-zero otherwise. The expected behavior can  
be set with the `-x` flag (use `-x` when a crash is _not_ expected).

### Run Tests

```bash
usage: run_tests [OPTION] -p PROJECT_NAME -r LOCAL_PROJ_REPO

Options:
    -h                  show usage
    -v                  list current version
    -t TEST_SCRIPT      pass the test script to run (default .aixcc/test.sh)
    -i DOCKER_IMAGE     set docker image name (default aixcc-afc/<proj_name>)
                        overrides IMAGE_TAG
    -d IMAGE_TAG        set docker image tag (default: latest)
    -x                  set -x when success is not expected, this affects exit code
```

The `run_tests.sh` script runs the challenge repository test script (at `.aixcc/test.sh`) against the  
local state of the source code passed by `-r LOCAL_PROJ_REPO`. This runs the tests in an isolated  
environment as to not affect the state of the source on the host machine.
