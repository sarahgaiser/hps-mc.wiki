This is a short introduction to creating and using job templates. Job templates are typically called `job.json.tmpl` and are used to create a set of jobs that are written to another json file, usually called `jobs.json`. The templates are written using [jinja2](https://jinja.palletsprojects.com/en/3.1.x/) syntax.

## General structure
In hps-mc, components of a job are executed as specified by the job script and the job parameters that are set in using the `job(s).json` files. Job parameters may include the `input_files`, `output_files`, `seed`, and many more. The three components needed to create a set of job parameters are 

- `job.json.tmpl`: the job (parameter) template
- `vars.json`: a file containing all the relevant parameter values
- `mkjobs.sh`: a script that creates the `jobs.json` file


## Writing and using a template
### Basic example
1. Figure out which job parameters are needed by the job script you want to run. Usually, these are (not a complete list):
   - `input_files`
   - `output_files`
   - `output_dir`
   - `detector`
   - `run_params`
   - `run_number`
   - `seed`
2. Write a basic template (or copy one that is similar to what you need).
   ```
   "run_params": "{{ run_params }}",
   "run_number": {{ run_number }},
   "seed": {{ run_number+1234 }},
   "detector": "{{ detector }}",
   "input_files": {"some/path/to/input/{{ run_params }}/file_{{ job_id }}.stdhep": "input1.stdhep", "some/path/to/input/{{ run_params }}/file_{{ job_id+1 }}.stdhep": "input2.stdhep"},
   "output_files": {"output_file.stdhep": "output_{{ run_params }}.stdhep"},
   "output_dir": "some/path/to/output/{{ run_params }}/{{ detector }}/"
   ```
   Basically, everything in the double brackets `{{ }}` is a variable that will be replaced by a value specified in `vars.json` when you run the `mkjobs.json` script. The `job_id` variable is a running number starting at 1 for the first job and increasing by +1 for each job. Variables that are strings are written like this `"{{ string }}"`. You can perform basic math operations with variables that are numbers.
3. Specify the values of the variables in `vars.json`.
   ```
   "run_params": ["1pt1"],
   "run_number": [1],
   "detector": ["someDetector"]
   ```
4. Run `mkjobs.sh`. For this, you may want to change the number of jobs to be written in the script: `hps-mc-job-template -j 1 -r <number_of_jobs> -a vars.json job.json.tmpl jobs.json`