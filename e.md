分析任务失败的原因 [2026-11-26 15:43:27,628] [ais_bench] [[32mINFO[0m] Harbor Job Config: job_name='details' jobs_dir=PosixPath('/var/tmp/autoeval-harbor-job-86c5d294-dc7c-4eeb-b0a4-a4e7be19dbf7/e90ae2dc4515d88c8d457c58c5783061790009c69865dcabb345f49f95cf0489/jobs/86c5d294-dc7c-4eeb-b0a4-a4e7be19dbf7/output/20261126_154315/results/83c99c1c-3b15-40eb-a341-8d57f263159f/harbor_deepswe-v1.1') n_attempts=1 install_only=False timeout_multiplier=1.0 agent_timeout_multiplier=None verifier_timeout_multiplier=None agent_setup_timeout_multiplier=None environment_build_timeout_multiplier=None debug=False n_concurrent_trials=4 quiet=False retry=RetryConfig(max_retries=0, include_exceptions=None, exclude_exceptions={'ApiUsageLimitError', 'VerifierTimeoutError', 'ModelNotFoundError', 'AgentSafetyRefusalError', 'AgentAuthenticationError', 'VerifierOutputParseError', 'AgentTimeoutError', 'RewardFileNotFoundError', 'RewardFileEmptyError'}, wait_multiplier=1.0, min_wait_sec=1.0, max_wait_sec=60.0) environment=EnvironmentConfig(type=<EnvironmentType.DOCKER: 'docker'>, import_path=None, force_build=False, delete=True, cpu_enforcement_policy=<ResourceMode.AUTO: 'auto'>, memory_enforcement_policy=<ResourceMode.AUTO: 'auto'>, override_cpus=None, override_memory_mb=None, override_storage_mb=None, override_gpus=None, override_tpu=None, suppress_override_warnings=False, mounts=None, extra_docker_compose=[], env={}, kwargs={}, extra_allowed_hosts=[]) verifier=VerifierConfig(override_timeout_sec=None, max_timeout_sec=None, include_logs=[], exclude_logs=[], env={}, import_path=None, kwargs={}, disable=False) metrics=[] agents=[AgentConfig(name='mini-swe-agent', import_path=None, model_name='deepseek-flash', n_concurrent=None, concurrency_group=None, skills=[], override_timeout_sec=None, override_setup_timeout_sec=None, max_timeout_sec=None, resume_trajectory=False, load_trajectory=None, extra_allowed_hosts=['172.16.0.1', '80.254.131.64'], include_logs=[], exclude_logs=[], kwargs={'max_tokens': 384000, 'model_info': {'input_cost_per_token': 0.0, 'max_input_tokens': 1048576, 'max_output_tokens': 384000, 'output_cost_per_token': 0.0}, 'config': {'agent': {'step_limit': 500}, 'model': {'model_class': 'litellm', 'model_kwargs': {'reasoning_effort': 'max', 'temperature': 1.0, 'top_p': 0.95}}}, 'cost_limit': 0, 'runtime_constraints': 'deepseek-v4.1-flash+deepswe', 'step_limit': 500}, env={'OPENAI_BASE_URL': 'http://80.254.131.64:8000/v1', 'OPENAI_API_KEY': '[REDACTED]', 'NO_PROXY': '80.254.131.64', 'no_proxy': '80.254.131.64'}, deps_path=None, mcp_servers=[])] datasets=[DatasetConfig(path=PosixPath('/data/deep-swe/tasks'), name=None, version=None, ref=None, registry_url=None, registry_path=None, repo=None, overwrite=False, download_dir=None, task_names=['abs-module-cache-flags'], exclude_task_names=None, n_tasks=None)] tasks=[] artifacts=[] extra_instruction_paths=[] source_jobs=[]
/opt/venvs/harbor/lib/python3.12/site-packages/harbor/models/task/config.py:839: UserWarning: Artifact sources overlap: '/logs/artifacts' (service 'main') and '/logs/artifacts/model.patch' (service 'main') map to the same location under the shared artifacts dir; on collision the first is kept and the rest are skipped at collection time.
  validate_artifact_entries(

Running Harbor Job:   0%|          | 0/1 [00:00<?, ?task/s]⠋ 0/1 Running trials...                                          0:00:00 -:--:--15:43:48 - LiteLLM:WARNING: get_model_cost_map.py:395 - LiteLLM: model cost map fetch attempt 1/3 failed (ConnectError fetching https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json: [Errno 99] Cannot assign requested address); retrying in 2.5s
15:43:48 - LiteLLM:WARNING: get_model_cost_map.py:794 - LiteLLM: Failed to fetch remote model cost map from https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json: ConnectError fetching https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json: [Errno 99] Cannot assign requested address. Falling back to local backup.

Running Harbor Job:   0%|          | 0/1 [00:22<?, ?task/s]
  + Exception Group Traceback (most recent call last):
  |   File "/opt/autoeval-cache/pier/ais_bench/benchmark/runners/harbor_runner.py", line 126, in _launch_inline
  |     built.run(task_state_manager=None)
  |   File "/opt/autoeval-cache/pier/ais_bench/benchmark/tasks/custom_tasks/harbor_task.py", line 54, in run
  |     job, job_result = self._run_harbor_job()
  |                       ^^^^^^^^^^^^^^^^^^^^^^
  |   File "/opt/autoeval-cache/pier/ais_bench/benchmark/tasks/custom_tasks/harbor_agent_task.py", line 67, in _run_harbor_job
  |     return self._run_with_tqdm(config, total_tasks)
  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  |   File "/opt/autoeval-cache/pier/ais_bench/benchmark/tasks/custom_tasks/harbor_task.py", line 284, in _run_with_tqdm
  |     self.job, self.job_result = run_async(_run_job())
  |                                 ^^^^^^^^^^^^^^^^^^^^^
  |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/cli/utils.py", line 62, in run_async
  |     return asyncio.run(coro)
  |            ^^^^^^^^^^^^^^^^^
  |   File "/usr/lib/python3.12/asyncio/runners.py", line 194, in run
  |     return runner.run(main)
  |            ^^^^^^^^^^^^^^^^
  |   File "/usr/lib/python3.12/asyncio/runners.py", line 118, in run
  |     return self._loop.run_until_complete(task)
  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  |   File "/usr/lib/python3.12/asyncio/base_events.py", line 687, in run_until_complete
  |     return future.result()
  |            ^^^^^^^^^^^^^^^
  |   File "/opt/autoeval-cache/pier/ais_bench/benchmark/tasks/custom_tasks/harbor_task.py", line 282, in _run_job
  |     return job, await job.run()
  |                 ^^^^^^^^^^^^^^^
  |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/job.py", line 1042, in run
  |     trial_results = await self._run_trials_with_queue(
  |                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/job.py", line 1192, in _run_trials_with_queue
  |     async with asyncio.TaskGroup() as tg:
  |   File "/usr/lib/python3.12/asyncio/taskgroups.py", line 145, in __aexit__
  |     raise me from None
  | ExceptionGroup: unhandled errors in a TaskGroup (1 sub-exception)
  +-+---------------- 1 ----------------
    | Traceback (most recent call last):
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/trial/queue.py", line 242, in _run_trial
    |     return await self._execute_trial_with_retries(trial_config)
    |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/trial/queue.py", line 201, in _execute_trial_with_retries
    |     trial = await Trial.create(trial_config)
    |             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/trial/trial.py", line 295, in create
    |     return SingleStepTrial(
    |            ^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/trial/single_step.py", line 30, in __init__
    |     super().__init__(
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/trial/trial.py", line 123, in __init__
    |     self._init_agent()
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/trial/trial.py", line 868, in _init_agent
    |     self.agent = AgentFactory.create_agent_from_config(
    |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/agents/factory.py", line 191, in create_agent_from_config
    |     return cls.create_agent_from_name(
    |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/agents/factory.py", line 111, in create_agent_from_name
    |     return agent_class(logs_dir=logs_dir, model_name=model_name, **kwargs)
    |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/agents/installed/mini_swe_agent.py", line 551, in __init__
    |     self._config_yaml = yaml.safe_dump(config, sort_keys=False)
    |                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/yaml/__init__.py", line 269, in safe_dump
    |     return dump_all([data], stream, Dumper=SafeDumper, **kwds)
    |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/yaml/__init__.py", line 241, in dump_all
    |     dumper.represent(data)
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/yaml/representer.py", line 27, in represent
    |     node = self.represent_data(data)
    |            ^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/yaml/representer.py", line 58, in represent_data
    |     node = self.yaml_representers[None](self, data)
    |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |   File "/opt/venvs/harbor/lib/python3.12/site-packages/yaml/representer.py", line 231, in represent_undefined
    |     raise RepresenterError("cannot represent an object", data)
    | yaml.representer.RepresenterError: ('cannot represent an object', {'agent': {'step_limit': 500}, 'model': {'model_class': 'litellm', 'model_kwargs': {'reasoning_effort': 'max', 'temperature': 1.0, 'top_p': 0.95}}})
    +------------------------------------

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/opt/autoeval-cache/pier/ais_bench/benchmark/cli/main.py", line 9, in <module>
    main()
  File "/opt/autoeval-cache/pier/ais_bench/benchmark/cli/main.py", line 6, in main
    task_manager.run()
  File "/opt/autoeval-cache/pier/ais_bench/benchmark/cli/task_manager.py", line 39, in run
    workflow_executor.execute()
  File "/opt/autoeval-cache/pier/ais_bench/benchmark/cli/workers.py", line 952, in execute
    worker.do_work(cfg)
  File "/opt/autoeval-cache/pier/ais_bench/benchmark/cli/workers.py", line 860, in do_work
    runner(tasks)
  File "/opt/autoeval-cache/pier/ais_bench/benchmark/runners/base.py", line 374, in __call__
    status = self.launch(tasks)
             ^^^^^^^^^^^^^^^^^^
  File "/opt/autoeval-cache/pier/ais_bench/benchmark/runners/harbor_runner.py", line 89, in launch
    return [self._launch_inline(tasks[0])]
            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/autoeval-cache/pier/ais_bench/benchmark/runners/harbor_runner.py", line 129, in _launch_inline
    self.logger.error(
TypeError: AISLogger.error() missing 1 required positional argument: 'msg'
[adaptor] status=failed exit_code=1 result=/var/tmp/autoeval-harbor-job-86c5d294-dc7c-4eeb-b0a4-a4e7be19dbf7/e90ae2dc4515d88c8d457c58c5783061790009c69865dcabb345f49f95cf0489/jobs/86c5d294-dc7c-4eeb-b0a4-a4e7be19dbf7/output/adaptor_result.json