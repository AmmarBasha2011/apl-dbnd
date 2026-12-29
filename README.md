Last updated: 2026-12-08

# مكتبة dbnd للغة APL

مكتبة dbnd للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `dbnd`.

## التثبيت

```
عمار مكتبة تحميل dbnd
```

أو من داخل مشروعك:

```apl
استورد dbnd
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `dbnd`، فلازم تكون متسطبة:

```
pip install dbnd
```

## الكلمات اللي بتضيفها

**249 عنصراً عربياً** (الدوال: 216، الثوابت: 33).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `دبند_ابي_اليرتس_إنشاء_اليرت` | `dbnd.api.alerts.create_alert` | دالة |
| `دبند_ابي_اليرتس_احذف_اليرتس` | `dbnd.api.alerts.delete_alerts` | دالة |
| `دبند_ابي_اليرتس_جلب_اليرتس_فيلتيريد` | `dbnd.api.alerts.get_alerts_filtered` | دالة |
| `دبند_ابي_اليرتس_شغّل_يف_جوب_يكسيستس` | `dbnd.api.alerts.run_if_job_exists` | دالة |
| `دبند_ابي_تراكينج_ابي_أضف_تاسك_رونس_ستشيما` | `dbnd.api.tracking_api.AddTaskRunsSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_تاسك_رونس_معلومات` | `dbnd.api.tracking_api.TaskRunsInfo` | دالة |
| `دبند_ابي_تراكينج_ابي_تاسك_رونس_معلومات_ستشيما` | `dbnd.api.tracking_api.TaskRunsInfoSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_تاسك_رونس_معلومات_ستشيما_ماك_شغّل_معلومات` | `dbnd.api.tracking_api.TaskRunsInfoSchema.make_run_info` | دالة |
| `دبند_ابي_تراكينج_ابي_تاسك_شغّل_محاولة_حدّث_ارجس` | `dbnd.api.tracking_api.TaskRunAttemptUpdateArgs` | دالة |
| `دبند_ابي_تراكينج_ابي_تاسك_شغّل_محاولة_حدّث_ارجس_ستشيما` | `dbnd.api.tracking_api.TaskRunAttemptUpdateArgsSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_تاسك_شغّل_محاولة_حدّث_ارجس_ستشيما_ماك_وبجيكت` | `dbnd.api.tracking_api.TaskRunAttemptUpdateArgsSchema.make_object` | دالة |
| `دبند_ابي_تراكينج_ابي_تراكينج_ساورك` | `dbnd.api.tracking_api.TrackingSource` | دالة |
| `دبند_ابي_تراكينج_ابي_تراكينج_ساورك_ستشيما` | `dbnd.api.tracking_api.TrackingSourceSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_تراكينج_ساورك_ستشيما_ماك_شغّل_معلومات` | `dbnd.api.tracking_api.TrackingSourceSchema.make_run_info` | دالة |
| `دبند_ابي_تراكينج_ابي_حدّث_تاسك_شغّل_محاولات_ستشيما` | `dbnd.api.tracking_api.UpdateTaskRunAttemptsSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_دبت_ميتاداتا_ستشيما` | `dbnd.api.tracking_api.DbtMetadataSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ساف_تاسك_شغّل_سجل_ستشيما` | `dbnd.api.tracking_api.SaveTaskRunLogSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ساف_يكستيرنال_لينكس_ستشيما` | `dbnd.api.tracking_api.SaveExternalLinksSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ستشيدوليد_جوب_ارجس_ستشيما` | `dbnd.api.tracking_api.ScheduledJobArgsSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ستشيدوليد_جوب_معلومات` | `dbnd.api.tracking_api.ScheduledJobInfo` | دالة |
| `دبند_ابي_تراكينج_ابي_ستشيدوليد_جوب_معلومات_ستشيما` | `dbnd.api.tracking_api.ScheduledJobInfoSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ستشيدوليد_جوب_معلومات_ستشيما_ماك_وبجيكت` | `dbnd.api.tracking_api.ScheduledJobInfoSchema.make_object` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_ارتيفاكت_ستشيما` | `dbnd.api.tracking_api.LogArtifactSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_تارجيت_ارجس` | `dbnd.api.tracking_api.LogTargetArgs` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_تارجيت_ارجس_اسديكت` | `dbnd.api.tracking_api.LogTargetArgs.asdict` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_تارجيت_ستشيما` | `dbnd.api.tracking_api.LogTargetSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_تارجيتس_ستشيما` | `dbnd.api.tracking_api.LogTargetsSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_داتاسيت_ارجس` | `dbnd.api.tracking_api.LogDatasetArgs` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_داتاسيت_ارجس_اسديكت` | `dbnd.api.tracking_api.LogDatasetArgs.asdict` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_داتاسيت_ستشيما` | `dbnd.api.tracking_api.LogDatasetSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_داتاسيت_ستشيما_بر_حمّل` | `dbnd.api.tracking_api.LogDatasetSchema.pre_load` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_داتاسيت_ستشيما_ماك_وبجيكت` | `dbnd.api.tracking_api.LogDatasetSchema.make_object` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_داتاسيتس_ستشيما` | `dbnd.api.tracking_api.LogDatasetsSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_متري_ارجس` | `dbnd.api.tracking_api.LogMetricArgs` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_متري_ارجس_انسخ` | `dbnd.api.tracking_api.LogMetricArgs.copy` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_متري_ستشيما` | `dbnd.api.tracking_api.LogMetricSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_ميتريكس_ستشيما` | `dbnd.api.tracking_api.LogMetricsSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_سجل_ميتريكس_ستشيما_ماك_وبجيكت` | `dbnd.api.tracking_api.LogMetricsSchema.make_object` | دالة |
| `دبند_ابي_تراكينج_ابي_ضبط_تاسك_شغّل_ريوسيد_ستشيما` | `dbnd.api.tracking_api.SetTaskRunReusedSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ضبط_داتاباند_شغّل_حالة_ستشيما` | `dbnd.api.tracking_api.SetDatabandRunStateSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ضبط_ونفينيشيد_تاسكس_حالة_شكمي` | `dbnd.api.tracking_api.SetUnfinishedTasksStateShcmea` | دالة |
| `دبند_ابي_تراكينج_ابي_هيرتبيت_ستشيما` | `dbnd.api.tracking_api.HeartbeatSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_يرفلو_تاسك_كونتيكست_ستشيما` | `dbnd.api.tracking_api.AirflowTaskContextSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_يرفلو_تاسك_كونتيكست_ستشيما_ماك_شغّل_معلومات` | `dbnd.api.tracking_api.AirflowTaskContextSchema.make_run_info` | دالة |
| `دبند_ابي_تراكينج_ابي_يرفلو_تاسك_معلومات` | `dbnd.api.tracking_api.AirflowTaskInfo` | دالة |
| `دبند_ابي_تراكينج_ابي_يرفلو_تاسك_معلومات_اسديكت` | `dbnd.api.tracking_api.AirflowTaskInfo.asdict` | دالة |
| `دبند_ابي_تراكينج_ابي_يرفلو_تاسك_معلومات_ستشيما` | `dbnd.api.tracking_api.AirflowTaskInfoSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_يرفلو_تاسك_معلومات_ستشيما_ماك_وبجيكت` | `dbnd.api.tracking_api.AirflowTaskInfoSchema.make_object` | دالة |
| `دبند_ابي_تراكينج_ابي_يرفلو_تاسك_ينفوس_ستشيما` | `dbnd.api.tracking_api.AirflowTaskInfosSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ينيت_شغّل_ارجس` | `dbnd.api.tracking_api.InitRunArgs` | دالة |
| `دبند_ابي_تراكينج_ابي_ينيت_شغّل_ارجس_اسديكت` | `dbnd.api.tracking_api.InitRunArgs.asdict` | دالة |
| `دبند_ابي_تراكينج_ابي_ينيت_شغّل_ارجس_ستشيما` | `dbnd.api.tracking_api.InitRunArgsSchema` | دالة |
| `دبند_ابي_تراكينج_ابي_ينيت_شغّل_ارجس_ستشيما_ماك_ينيت_شغّل_ارجس` | `dbnd.api.tracking_api.InitRunArgsSchema.make_init_run_args` | دالة |
| `دبند_ابي_تراكينج_ابي_ينيت_شغّل_ستشيما` | `dbnd.api.tracking_api.InitRunSchema` | دالة |
| `دبند_ابي_تسجيل_ابي_ستشيما_سجل_ميساج_ستشيما` | `dbnd.api.logging_api_schema.LogMessageSchema` | دالة |
| `دبند_ابي_جوبس_جلب_جوب_حسب_اسم` | `dbnd.api.jobs.get_job_by_name` | دالة |
| `دبند_ابي_جوبس_هل_جوب_يكسيستس` | `dbnd.api.jobs.is_job_exists` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت` | `dbnd.api.databand_client.DatabandClient` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_بويلد_داتاباند_كلينت` | `dbnd.api.databand_client.DatabandClient.build_databand_client` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_أول_تاسك_شغّل_خطأ` | `dbnd.api.databand_client.DatabandClient.get_first_task_run_error` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_تاسك_شغّل_معلومات` | `dbnd.api.databand_client.DatabandClient.get_task_run_info` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_ستشيدوليد_جوب_حسب_جوب_اسم` | `dbnd.api.databand_client.DatabandClient.get_scheduled_job_by_job_name` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_ستشيدوليد_جوبس_حسب_ستشيدوليد_جوب_ويد` | `dbnd.api.databand_client.DatabandClient.get_scheduled_jobs_by_scheduled_job_uid` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_شغّل_معلومات` | `dbnd.api.databand_client.DatabandClient.get_run_info` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_شغّل_معلومات_حسب_داج_يد` | `dbnd.api.databand_client.DatabandClient.get_run_info_by_dag_id` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_شغّل_معلومات_حسب_شغّل_ويد` | `dbnd.api.databand_client.DatabandClient.get_run_info_by_run_uid` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_كل_رونس_معلومات` | `dbnd.api.databand_client.DatabandClient.get_all_runs_info` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_ميتريكس` | `dbnd.api.databand_client.DatabandClient.get_metrics` | دالة |
| `دبند_ابي_داتاباند_كلينت_داتاباند_كلينت_جلب_ميتريكس_اس_قاموس` | `dbnd.api.databand_client.DatabandClient.get_metrics_as_dict` | دالة |
| `دبند_ابي_رونس_كيل_شغّل` | `dbnd.api.runs.kill_run` | دالة |
| `دبند_ابي_ستشيدولير_احذف_ستشيدوليد_جوب` | `dbnd.api.scheduler.delete_scheduled_job` | دالة |
| `دبند_ابي_ستشيدولير_باتش_ستشيدوليد_جوب` | `dbnd.api.scheduler.patch_scheduled_job` | دالة |
| `دبند_ابي_ستشيدولير_بوست_ستشيدوليد_جوب` | `dbnd.api.scheduler.post_scheduled_job` | دالة |
| `دبند_ابي_ستشيدولير_جلب_ستشيدوليد_جوب_حسب_اسم` | `dbnd.api.scheduler.get_scheduled_job_by_name` | دالة |
| `دبند_ابي_ستشيدولير_جلب_ستشيدوليد_جوبس` | `dbnd.api.scheduler.get_scheduled_jobs` | دالة |
| `دبند_ابي_ستشيدولير_ستشيدوليد_جوب_ناميد_صف` | `dbnd.api.scheduler.ScheduledJobNamedTuple` | دالة |
| `دبند_ابي_ستشيدولير_ضبط_ستشيدوليد_جوب_اكتيف` | `dbnd.api.scheduler.set_scheduled_job_active` | دالة |
| `دبند_ابي_ستشيدولير_هل_ستشيدوليد_جوب_يكسيستس` | `dbnd.api.scheduler.is_scheduled_job_exists` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_ديفينيتيون_بارام_ستشيما` | `dbnd.api.serialization.task.TaskDefinitionParamSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_ديفينيتيون_بارام_ستشيما_ماك_تاسك_ديفينيتيون_بارام` | `dbnd.api.serialization.task.TaskDefinitionParamSchema.make_task_definition_param` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_ديفينيتيون_معلومات_ستشيما` | `dbnd.api.serialization.task.TaskDefinitionInfoSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_ديفينيتيون_معلومات_ستشيما_ماك_تاسك_ديفينيتيون` | `dbnd.api.serialization.task.TaskDefinitionInfoSchema.make_task_definition` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_شغّل_بارام_ستشيما` | `dbnd.api.serialization.task.TaskRunParamSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_شغّل_بارام_ستشيما_فرّغ_قيمة_ساف` | `dbnd.api.serialization.task.TaskRunParamSchema.dump_value_safe` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_شغّل_بارام_ستشيما_ماسك_سينسيتيف_قيم` | `dbnd.api.serialization.task.TaskRunParamSchema.mask_sensitive_values` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_شغّل_بارام_ستشيما_ماك_تاسك_شغّل_بارام` | `dbnd.api.serialization.task.TaskRunParamSchema.make_task_run_param` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_شغّل_معلومات_ستشيما` | `dbnd.api.serialization.task.TaskRunInfoSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_تاسك_شغّل_معلومات_ستشيما_ماك_تاسك_شغّل` | `dbnd.api.serialization.task.TaskRunInfoSchema.make_task_run` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_شغّل_ينف_تاسك_شغّل_ينف_معلومات_ستشيما` | `dbnd.api.serialization.task_run_env.TaskRunEnvInfoSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_تاسك_شغّل_ينف_تاسك_شغّل_ينف_معلومات_ستشيما_ماك_وبجيكت` | `dbnd.api.serialization.task_run_env.TaskRunEnvInfoSchema.make_object` | دالة |
| `دبند_ابي_سيرياليزاتيون_شغّل_روت_شغّل_معلومات_ستشيما` | `dbnd.api.serialization.run.RootRunInfoSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_شغّل_روت_شغّل_معلومات_ستشيما_ماك_وبجيكت` | `dbnd.api.serialization.run.RootRunInfoSchema.make_object` | دالة |
| `دبند_ابي_سيرياليزاتيون_شغّل_ستشيدوليد_شغّل_معلومات_ستشيما` | `dbnd.api.serialization.run.ScheduledRunInfoSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_شغّل_ستشيدوليد_شغّل_معلومات_ستشيما_ماك_وبجيكت` | `dbnd.api.serialization.run.ScheduledRunInfoSchema.make_object` | دالة |
| `دبند_ابي_سيرياليزاتيون_شغّل_شغّل_معلومات_ستشيما` | `dbnd.api.serialization.run.RunInfoSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_شغّل_شغّل_معلومات_ستشيما_ماك_شغّل_معلومات` | `dbnd.api.serialization.run.RunInfoSchema.make_run_info` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_ارتيفاكت_ستشيما` | `dbnd.api.serialization.common.ArtifactSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_تارجيت_معلومات_ستشيما` | `dbnd.api.serialization.common.TargetInfoSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_تارجيت_معلومات_ستشيما_ماك_تارجيت` | `dbnd.api.serialization.common.TargetInfoSchema.make_target` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_تاسك_شغّل_محاولة_ستشيما` | `dbnd.api.serialization.common.TaskRunAttemptSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_خطأ_معلومات_ستشيما` | `dbnd.api.serialization.common.ErrorInfoSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_خطأ_معلومات_ستشيما_ماك_وبجيكت` | `dbnd.api.serialization.common.ErrorInfoSchema.make_object` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_متري_ستشيما` | `dbnd.api.serialization.common.MetricSchema` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_متري_ستشيما_ماك_وبجيكت` | `dbnd.api.serialization.common.MetricSchema.make_object` | دالة |
| `دبند_ابي_سيرياليزاتيون_كومون_يكستيرنال_ورل_ستشيما` | `dbnd.api.serialization.common.ExternalUrlSchema` | دالة |
| `دبند_ابي_شاريد_ستشيماس_اليرتس_ديف_ستشيما_ML_اليرت` | `dbnd.api.shared_schemas.alerts_def_schema.MLAlert` | دالة |
| `دبند_ابي_شاريد_ستشيماس_اليرتس_ديف_ستشيما_اليرت_ديفس_ستشيما` | `dbnd.api.shared_schemas.alerts_def_schema.AlertDefsSchema` | دالة |
| `دبند_ابي_شاريد_ستشيماس_اليرتس_ديف_ستشيما_اليرت_ديفس_ستشيما_بريبير` | `dbnd.api.shared_schemas.alerts_def_schema.AlertDefsSchema.prepere` | دالة |
| `دبند_ابي_شاريد_ستشيماس_جوب_ستشيما_جوب_ستشيما_V_2` | `dbnd.api.shared_schemas.job_schema.JobSchemaV2` | دالة |
| `دبند_ابي_شاريد_ستشيماس_جوب_ستشيما_جوبس_ضبط_ارتشيف_ستشيما` | `dbnd.api.shared_schemas.job_schema.JobsSetArchiveSchema` | دالة |
| `دبند_ابي_شاريد_ستشيماس_ستشيدوليد_جوب_ستشيما_اليرت_يفينت_ستشيما` | `dbnd.api.shared_schemas.scheduled_job_schema.AlertEventSchema` | دالة |
| `دبند_ابي_شاريد_ستشيماس_ستشيدوليد_جوب_ستشيما_ستشيدوليد_جوب_ستشيما_V_2` | `dbnd.api.shared_schemas.scheduled_job_schema.ScheduledJobSchemaV2` | دالة |
| `دبند_ابي_شاريد_ستشيماس_ستشيدوليد_جوب_ستشيما_فاليدات_كرون` | `dbnd.api.shared_schemas.scheduled_job_schema.validate_cron` | دالة |
| `دبند_ابي_شاريد_ستشيماس_يرفلو_مونيتور_مونيتور_إعداد_ستشيما` | `dbnd.api.shared_schemas.airflow_monitor.MonitorConfigSchema` | دالة |
| `دبند_ابي_شاريد_ستشيماس_يرفلو_مونيتور_هل_ورل_فاليد` | `dbnd.api.shared_schemas.airflow_monitor.is_url_valid` | دالة |
| `دبند_ابي_شاريد_ستشيماس_يرفلو_مونيتور_ورل_فاليداتيون` | `dbnd.api.shared_schemas.airflow_monitor.url_validation` | دالة |
| `دبند_ابي_شاريد_ستشيماس_يرفلو_مونيتور_يرفلو_سيرفير_معلومات` | `dbnd.api.shared_schemas.airflow_monitor.AirflowServerInfo` | دالة |
| `دبند_ابي_شاريد_ستشيماس_يرفلو_مونيتور_يرفلو_سيرفير_معلومات_إلى_قاموس` | `dbnd.api.shared_schemas.airflow_monitor.AirflowServerInfo.to_dict` | دالة |
| `دبند_ابي_شاريد_ستشيماس_يرفلو_مونيتور_يرفلو_سيرفير_معلومات_ستشيما` | `dbnd.api.shared_schemas.airflow_monitor.AirflowServerInfoSchema` | دالة |
| `دبند_ابي_شاريد_ستشيماس_يرفلو_مونيتور_يرفلو_سيرفير_معلومات_ستشيما_ماك_وبجيكت` | `dbnd.api.shared_schemas.airflow_monitor.AirflowServerInfoSchema.make_object` | دالة |
| `دبند_ابي_كويري_بارامس_إنشاء_صفّي_بويلدير` | `dbnd.api.query_params.create_filter_builder` | دالة |
| `دبند_ابي_كويري_بارامس_إنشاء_فيلتيرس_بويلدير` | `dbnd.api.query_params.create_filters_builder` | دالة |
| `دبند_ابي_كويري_بارامس_بويلد_صفّي` | `dbnd.api.query_params.build_filter` | دالة |
| `دبند_ابي_كويري_بارامس_بويلد_كويري_ابي_بارامس` | `dbnd.api.query_params.build_query_api_params` | دالة |
| `دبند_ابي_يرفلو_تزامن_إنشاء_يرفلو_ينستانك` | `dbnd.api.airflow_sync.create_airflow_instance` | دالة |
| `دبند_ابي_يرفلو_تزامن_ارتشيف_يرفلو_ينستانك` | `dbnd.api.airflow_sync.archive_airflow_instance` | دالة |
| `دبند_ابي_يرفلو_تزامن_جينيرات_اكسيس_توكين` | `dbnd.api.airflow_sync.generate_access_token` | دالة |
| `دبند_ابي_يرفلو_تزامن_قائمة_سينسيد_يرفلو_ينستانسيس` | `dbnd.api.airflow_sync.list_synced_airflow_instances` | دالة |
| `دبند_ابي_يرفلو_تزامن_يديت_يرفلو_ينستانك` | `dbnd.api.airflow_sync.edit_airflow_instance` | دالة |
| `دبند_بروفيديرس_دبت_دبت_ادابتيرس_ادابتير` | `dbnd.providers.dbt.dbt_adapters.Adapter` | دالة |
| `دبند_بروفيديرس_دبت_دبت_ادابتيرس_ادابتير_ادابتيرس` | `dbnd.providers.dbt.dbt_adapters.Adapter.adapters` | دالة |
| `دبند_بروفيديرس_دبت_دبت_ادابتيرس_ادابتير_فروم_بروفيل` | `dbnd.providers.dbt.dbt_adapters.Adapter.from_profile` | دالة |
| `دبند_بروفيديرس_دبت_دبت_ادابتيرس_ادابتير_كونيكتيون` | `dbnd.providers.dbt.dbt_adapters.Adapter.connection` | دالة |
| `دبند_بروفيديرس_دبت_دبت_ادابتيرس_ادابتير_يكستراكت_هوست` | `dbnd.providers.dbt.dbt_adapters.Adapter.extract_host` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_جلب_اكاونت_ديتيلس` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.get_account_details` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_جلب_بروجيكت_اسم` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.get_project_name` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_جلب_شغّل` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.get_run` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_جلب_شغّل_ريسولتس_ارتيفاكت` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.get_run_results_artifact` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_جلب_مانيفيست_ارتيفاكت` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.get_manifest_artifact` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_جلب_ينفيرونمينت` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.get_environment` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_سيند_ريكويست` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.send_request` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_قائمة_رونس` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.list_runs` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_قائمة_ينفيرونمينتس` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.list_environments` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_كويري_دبت_تيست_ريسولتس` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.query_dbt_test_results` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_كويري_دبت_شغّل_ريسولتس` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.query_dbt_run_results` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_كويري_ميتا_بيانات_ابي` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.query_meta_data_api` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_جلب_شغّل_بيانات_فروم_دبت` | `dbnd.providers.dbt.dbt_cloud.get_run_data_from_dbt` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كلاود_كوليكت_بيانات_فروم_دبت_كلاود` | `dbnd.providers.dbt.dbt_cloud.collect_data_from_dbt_cloud` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كور_دبت_كور_اسيتس` | `dbnd.providers.dbt.dbt_core.DbtCoreAssets` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كور_دبت_كور_اسيتس_يكستراكت_ميتاداتا` | `dbnd.providers.dbt.dbt_core.DbtCoreAssets.extract_metadata` | دالة |
| `دبند_بروفيديرس_دبت_دبت_كور_كوليكت_بيانات_فروم_دبت_كور` | `dbnd.providers.dbt.dbt_core.collect_data_from_dbt_core` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_إنشاء_شغّل_ويد_فور_داتابريكس_نوتيبوك` | `dbnd.providers.spark.dbnd_databricks.create_run_uid_for_databricks_notebook` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_اتاتش_لينك_إلى_داتابريكس_نوتيبوك` | `dbnd.providers.spark.dbnd_databricks.attach_link_to_databricks_notebook` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_جلب_داتابريكس_نوتيبوك_كونتيكست` | `dbnd.providers.spark.dbnd_databricks.get_databricks_notebook_context` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_جلب_داتابريكس_نوتيبوك_كونتيكست_ليجاسي` | `dbnd.providers.spark.dbnd_databricks.get_databricks_notebook_context_legacy` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_ريجيستير_عند_سيل_يكسيت_اكتيون` | `dbnd.providers.spark.dbnd_databricks.register_on_cell_exit_action` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_ساف_جلب_داتابريكس_نوتيبوك_اسم` | `dbnd.providers.spark.dbnd_databricks.safe_get_databricks_notebook_name` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_هل_داتابريكس_نوتيبوك_ينف` | `dbnd.providers.spark.dbnd_databricks.is_databricks_notebook_env` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_هل_يبيثون_ينف` | `dbnd.providers.spark.dbnd_databricks.is_ipython_env` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_داتابريكس_ونريجيستير_عند_سيل_يكسيت_اكتيون` | `dbnd.providers.spark.dbnd_databricks.unregister_on_cell_exit_action` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_سبارك_ينيت_تري_حمّل_سبارك_ينف` | `dbnd.providers.spark.dbnd_spark_init.try_load_spark_env` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_سبارك_ينيت_جلب_قيمة_فروم_سبارك_ينف` | `dbnd.providers.spark.dbnd_spark_init.get_value_from_spark_env` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_سبارك_ينيت_حمّل_سبارك_ينف` | `dbnd.providers.spark.dbnd_spark_init.load_spark_env` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_سبارك_ينيت_فيريفي_سبارك_بر_كونديتيونس` | `dbnd.providers.spark.dbnd_spark_init.verify_spark_pre_conditions` | دالة |
| `دبند_بروفيديرس_سبارك_دبند_سبارك_ينيت_يملك_اكتيف_سبارك_سيسيون` | `dbnd.providers.spark.dbnd_spark_init.has_active_spark_session` | دالة |
| `دبند_بروفيديرس_سبارك_سبارك_جفم_كونتيكست_جفم_كونتيكست_ماناجير` | `dbnd.providers.spark.spark_jvm_context.jvm_context_manager` | دالة |
| `دبند_بروفيديرس_سبارك_سبارك_جفم_كونتيكست_ضبط_جفم_كونتيكست` | `dbnd.providers.spark.spark_jvm_context.set_jvm_context` | دالة |
| `دبند_بروفيديرس_سبارك_سبارك_ملف_لوجير_اتاتش_سبارك_لوجير` | `dbnd.providers.spark.spark_file_logger.attach_spark_logger` | دالة |
| `دبند_بروفيديرس_سبارك_سبارك_ملف_لوجير_تري_جلب_سبارك_لوجير` | `dbnd.providers.spark.spark_file_logger.try_get_spark_logger` | دالة |
| `دبند_بروفيديرس_سبارك_سبارك_ملف_لوجير_ديتاتش_سبارك_لوجير` | `dbnd.providers.spark.spark_file_logger.detach_spark_logger` | دالة |
| `دبند_بروفيديرس_سبارك_سبارك_ملف_لوجير_سبارك_جفم_سجل_إلى_ملف` | `dbnd.providers.spark.spark_file_logger.spark_jvm_log_to_file` | دالة |
| `دبند_بروفيديرس_سبارك_سبارك_يرفلو_كونتيكست_تري_جلب_يرفلو_كونتيكست_فروم_سبارك_كونف` | `dbnd.providers.spark.spark_airflow_context.try_get_airflow_context_from_spark_conf` | دالة |
| `دبند_بروفيديرس_سبارك_سبارك_يرفلو_كونتيكست_فاليدات_سبارك_يرفلو_كونف` | `dbnd.providers.spark.spark_airflow_context.validate_spark_airflow_conf` | دالة |
| `دبند_دوكتور_تشيك_دبند_دوكتور` | `dbnd.doctor.check.dbnd_doctor` | دالة |
| `دبند_دوكتور_دوكتور_ريبورت_بويلدير_دوكتور_ستاتوس_ريبورت_بويلدير` | `dbnd.doctor.doctor_report_builder.DoctorStatusReportBuilder` | دالة |
| `دبند_دوكتور_دوكتور_ريبورت_بويلدير_دوكتور_ستاتوس_ريبورت_بويلدير_أضف_سوب_ريبورت` | `dbnd.doctor.doctor_report_builder.DoctorStatusReportBuilder.add_sub_report` | دالة |
| `دبند_دوكتور_دوكتور_ريبورت_بويلدير_دوكتور_ستاتوس_ريبورت_بويلدير_جلب_ستاتوس_نص` | `dbnd.doctor.doctor_report_builder.DoctorStatusReportBuilder.get_status_str` | دالة |
| `دبند_دوكتور_دوكتور_ريبورت_بويلدير_دوكتور_ستاتوس_ريبورت_بويلدير_جلب_ستاتوس_نص_اند_برينت` | `dbnd.doctor.doctor_report_builder.DoctorStatusReportBuilder.get_status_str_and_print` | دالة |
| `دبند_دوكتور_دوكتور_ريبورت_بويلدير_دوكتور_ستاتوس_ريبورت_بويلدير_سجل` | `dbnd.doctor.doctor_report_builder.DoctorStatusReportBuilder.log` | دالة |
| `دبند_دوكتور_سانيتي_دبند_سانيتي_تراكيد_فونك` | `dbnd.doctor.sanity.dbnd_sanity_tracked_func` | دالة |
| `دبند_دوكتور_سانيتي_دبند_سانيتي_تشيك_تراكينج` | `dbnd.doctor.sanity.dbnd_sanity_check_tracking` | دالة |
| `دبند_دوكتور_سيستيم_بيثون_بيثون_ستاتوس` | `dbnd.doctor.system_python.python_status` | دالة |
| `دبند_دوكتور_سيستيم_تسجيل_تسجيل_ستاتوس` | `dbnd.doctor.system_logging.logging_status` | دالة |
| `دبند_دوكتور_سيستيم_دبند_دبند_ستاتوس` | `dbnd.doctor.system_dbnd.dbnd_status` | دالة |
| `دبند_دوكتور_سيستيم_دبند_دبند_ينفيرون` | `dbnd.doctor.system_dbnd.dbnd_environ` | دالة |
| `دبند_دوكتور_سيستيم_يرفلو_يرفلو_ستاتوس` | `dbnd.doctor.system_airflow.airflow_status` | دالة |
| `دبند_دوكتور_سيستيم_يرفلو_يرفلو_ينفيرون` | `dbnd.doctor.system_airflow.airflow_environ` | دالة |
| `دبند_كلي_كمد_اليرتس_اسيجن_وبيراتور_إلى_اليرت_نوع` | `dbnd.cli.cmd_alerts.assign_operator_to_alert_type` | دالة |
| `دبند_كلي_كمد_اليرتس_برينت_تابل` | `dbnd.cli.cmd_alerts.print_table` | دالة |
| `دبند_كلي_كمد_اليرتس_بويلد_اليرتس_تابل` | `dbnd.cli.cmd_alerts.build_alerts_table` | دالة |
| `دبند_كلي_كمد_اليرتس_بيند_إنشاء_إلى_سوبورتيد_اليرت` | `dbnd.cli.cmd_alerts.bind_create_to_supported_alert` | دالة |
| `دبند_كلي_كمد_اليرتس_تاسك_شغّل_حالة_تشويك` | `dbnd.cli.cmd_alerts.TaskRunStateChoice` | دالة |
| `دبند_كلي_كمد_اليرتس_تاسك_شغّل_حالة_تشويك_كونفيرت` | `dbnd.cli.cmd_alerts.TaskRunStateChoice.convert` | دالة |
| `دبند_كلي_كمد_اليرتس_جلب_خيار` | `dbnd.cli.cmd_alerts.get_option` | دالة |
| `دبند_كلي_كمد_اليرتس_ريجيستير_إنشاء_كوماند_إلى_اليرتس` | `dbnd.cli.cmd_alerts.register_create_command_to_alerts` | دالة |
| `دبند_كلي_كمد_اليرتس_سيفيريتي` | `dbnd.cli.cmd_alerts.Severity` | دالة |
| `دبند_كلي_كمد_اليرتس_سيفيريتي_كونفيرت` | `dbnd.cli.cmd_alerts.Severity.convert` | دالة |
| `دبند_كلي_كمد_اليرتس_شغّل_حالة_تشويك` | `dbnd.cli.cmd_alerts.RunStateChoice` | دالة |
| `دبند_كلي_كمد_اليرتس_شغّل_حالة_تشويك_كونفيرت` | `dbnd.cli.cmd_alerts.RunStateChoice.convert` | دالة |
| `دبند_كلي_كمد_اليرتس_فاليدات_باسيد_خيارات` | `dbnd.cli.cmd_alerts.validate_passed_options` | دالة |
| `دبند_كلي_كمد_اليرتس_فاليدات_خيار` | `dbnd.cli.cmd_alerts.validate_option` | دالة |
| `دبند_كلي_كمد_اليرتس_كمد_إنشاء_اليرت` | `dbnd.cli.cmd_alerts.cmd_create_alert` | دالة |
| `دبند_كلي_كمد_يرفلو_تزامن_برينت_تابل` | `dbnd.cli.cmd_airflow_sync.print_table` | دالة |
| `دبند_كلي_كمد_يرفلو_تزامن_بويلد_ينستانسيس_تابل` | `dbnd.cli.cmd_airflow_sync.build_instances_table` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت` | `dbnd.utils.api_client.ApiClient` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_إنشاء_سيسيون` | `dbnd.utils.api_client.ApiClient.create_session` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_ابي_ريكويست` | `dbnd.utils.api_client.ApiClient.api_request` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_احذف_سيسيون` | `dbnd.utils.api_client.ApiClient.remove_session` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_انونيماوس_سيسيون` | `dbnd.utils.api_client.ApiClient.anonymous_session` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_اوثينتيكاتيد_سيسيون` | `dbnd.utils.api_client.ApiClient.authenticated_session` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_هل_ريدي` | `dbnd.utils.api_client.ApiClient.is_ready` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_هل_سيسيون_منتهي` | `dbnd.utils.api_client.ApiClient.is_session_expired` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_هل_كونفيجوريد` | `dbnd.utils.api_client.ApiClient.is_configured` | دالة |
| `دبند_وتيلس_ابي_كلينت_ابي_كلينت_يملك_كريدينتيالس` | `dbnd.utils.api_client.ApiClient.has_credentials` | دالة |
| `دبند_وتيلس_هيلبيرس_جلب_كالابل_اسم` | `dbnd.utils.helpers.get_callable_name` | دالة |
| `دبند_ابي_تراكينج_ابي_يرفلو_ساورك_TYPE` | `dbnd.api.tracking_api.AIRFLOW_SOURCE_TYPE` | ثابت |
| `دبند_ابي_سيرياليزاتيون_تاسك_افتراضي_ماسكينج_VALUE` | `dbnd.api.serialization.task.DEFAULT_MASKING_VALUE` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كلاود_DBT_CLOUD_ساورك` | `dbnd.providers.dbt.dbt_cloud.DBT_CLOUD_SOURCE` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_ادمينيستراتيف_API_سوفيكس` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.ADMINISTRATIVE_API_SUFFIX` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_افتراضي_API_نيتلوك` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.DEFAULT_API_NETLOC` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كلاود_ابي_كلينت_دبت_كلاود_ابي_كلينت_افتراضي_ميتاداتا_API_URL` | `dbnd.providers.dbt.dbt_cloud_api_client.DbtCloudApiClient.DEFAULT_METADATA_API_URL` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كلاود_افتراضي_API_URL` | `dbnd.providers.dbt.dbt_cloud.DEFAULT_API_URL` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كلاود_تراكير_ميسينج_ميساج` | `dbnd.providers.dbt.dbt_cloud.TRACKER_MISSING_MESSAGE` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كور_DBT_CORE_ساورك` | `dbnd.providers.dbt.dbt_core.DBT_CORE_SOURCE` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كور_افتراضي_DBT_CORE_بروجيكت_NAME` | `dbnd.providers.dbt.dbt_core.DEFAULT_DBT_CORE_PROJECT_NAME` | ثابت |
| `دبند_بروفيديرس_دبت_دبت_كور_تراكير_ميسينج_ميساج` | `dbnd.providers.dbt.dbt_core.TRACKER_MISSING_MESSAGE` | ثابت |
| `دبند_بروفيديرس_سبارك_دبند_سبارك_ينيت_ENV_DBND_فيربوس` | `dbnd.providers.spark.dbnd_spark_init.ENV_DBND__VERBOSE` | ثابت |
| `دبند_كلي_كمد_اليرتس_IS_STR_VALUE_HELP` | `dbnd.cli.cmd_alerts.IS_STR_VALUE_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_LIST_HELP_MSG` | `dbnd.cli.cmd_alerts.LIST_HELP_MSG` | ثابت |
| `دبند_كلي_كمد_اليرتس_RANGE_ALERT_BASE_LINE_HELP` | `dbnd.cli.cmd_alerts.RANGE_ALERT_BASE_LINE_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_RANGE_ALERT_RANGE_HELP` | `dbnd.cli.cmd_alerts.RANGE_ALERT_RANGE_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_إنشاء_HELP_MSG` | `dbnd.cli.cmd_alerts.CREATE_HELP_MSG` | ثابت |
| `دبند_كلي_كمد_اليرتس_احذف_HELP_MSG` | `dbnd.cli.cmd_alerts.DELETE_HELP_MSG` | ثابت |
| `دبند_كلي_كمد_اليرتس_انومالي_ALERT_LOOK_BACK_HELP` | `dbnd.cli.cmd_alerts.ANOMALY_ALERT_LOOK_BACK_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_انومالي_ALERT_سينسيتيفيتي_HELP` | `dbnd.cli.cmd_alerts.ANOMALY_ALERT_SENSITIVITY_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_IS_STR_VALUE_HELP` | `dbnd.cli.cmd_alerts_constants.IS_STR_VALUE_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_LIST_HELP_MSG` | `dbnd.cli.cmd_alerts_constants.LIST_HELP_MSG` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_RANGE_ALERT_BASE_LINE_HELP` | `dbnd.cli.cmd_alerts_constants.RANGE_ALERT_BASE_LINE_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_RANGE_ALERT_RANGE_HELP` | `dbnd.cli.cmd_alerts_constants.RANGE_ALERT_RANGE_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_إنشاء_HELP_MSG` | `dbnd.cli.cmd_alerts_constants.CREATE_HELP_MSG` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_احذف_HELP_MSG` | `dbnd.cli.cmd_alerts_constants.DELETE_HELP_MSG` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_انومالي_ALERT_LOOK_BACK_HELP` | `dbnd.cli.cmd_alerts_constants.ANOMALY_ALERT_LOOK_BACK_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_انومالي_ALERT_سينسيتيفيتي_HELP` | `dbnd.cli.cmd_alerts_constants.ANOMALY_ALERT_SENSITIVITY_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_كونستانتس_متري_HELP` | `dbnd.cli.cmd_alerts_constants.METRIC_HELP` | ثابت |
| `دبند_كلي_كمد_اليرتس_متري_HELP` | `dbnd.cli.cmd_alerts.METRIC_HELP` | ثابت |
| `دبند_كلي_كمد_يرفلو_تزامن_BYTES_IN_KB` | `dbnd.cli.cmd_airflow_sync.BYTES_IN_KB` | ثابت |
| `دبند_وتيلس_ابي_كلينت_افتراضي_ريكويست_مهلة` | `dbnd.utils.api_client.DEFAULT_REQUEST_TIMEOUT` | ثابت |
| `دبند_وتيلس_ابي_كلينت_افتراضي_سيسيون_KEY_ERROR_MAX_RETRY` | `dbnd.utils.api_client.DEFAULT_SESSION_KEY_ERROR_MAX_RETRY` | ثابت |
