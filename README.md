# مكتبة jfx_bridge للغة APL

مكتبة jfx_bridge للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `jfx_bridge`.

## التثبيت

```
عمار مكتبة تحميل jfx_bridge
```

أو من داخل مشروعك:

```apl
استورد jfx_bridge
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `jfx_bridge`، فلازم تكون متسطبة:

```
pip install jfx-bridge
```

## الكلمات اللي بتضيفها

**227 عنصراً عربياً** (الدوال: 170، الثوابت: 57).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جفكس_بريدج_بريدج_إحصاءات` | `jfx_bridge.bridge.Stats` | دالة |
| `جفكس_بريدج_بريدج_إحصاءات_أضف_هيت` | `jfx_bridge.bridge.Stats.add_hit` | دالة |
| `جفكس_بريدج_بريدج_إحصاءات_أضف_وقت` | `jfx_bridge.bridge.Stats.add_time` | دالة |
| `جفكس_بريدج_بريدج_إحصاءات_إجمالي_هيتس` | `jfx_bridge.bridge.Stats.total_hits` | دالة |
| `جفكس_بريدج_بريدج_إحصاءات_إجمالي_وقت` | `jfx_bridge.bridge.Stats.total_time` | دالة |
| `جفكس_بريدج_بريدج_إحصاءات_انسخ` | `jfx_bridge.bridge.Stats.copy` | دالة |
| `جفكس_بريدج_بريدج_إحصاءات_هيت` | `jfx_bridge.bridge.stats_hit` | دالة |
| `جفكس_بريدج_بريدج_إحصاءات_وقت` | `jfx_bridge.bridge.stats_time` | دالة |
| `جفكس_بريدج_بريدج_اقرأ_بالضبط` | `jfx_bridge.bridge.read_exactly` | دالة |
| `جفكس_بريدج_بريدج_اقرأ_حجم_اند_بيانات_فروم_سوكيت` | `jfx_bridge.bridge.read_size_and_data_from_socket` | دالة |
| `جفكس_بريدج_بريدج_اكتب_حجم_اند_بيانات_إلى_سوكيت` | `jfx_bridge.bridge.write_size_and_data_to_socket` | دالة |
| `جفكس_بريدج_بريدج_بريدج_استثناء` | `jfx_bridge.bridge.BridgeException` | دالة |
| `جفكس_بريدج_بريدج_بريدج_ريسبونس` | `jfx_bridge.bridge.BridgeResponse` | دالة |
| `جفكس_بريدج_بريدج_بريدج_ريسبونس_جلب` | `jfx_bridge.bridge.BridgeResponse.get` | دالة |
| `جفكس_بريدج_بريدج_بريدج_ريسبونس_ضبط` | `jfx_bridge.bridge.BridgeResponse.set` | دالة |
| `جفكس_بريدج_بريدج_بريدج_ريسبونس_ماناجير` | `jfx_bridge.bridge.BridgeResponseManager` | دالة |
| `جفكس_بريدج_بريدج_بريدج_ريسبونس_ماناجير_أضف_ريسبونس` | `jfx_bridge.bridge.BridgeResponseManager.add_response` | دالة |
| `جفكس_بريدج_بريدج_بريدج_ريسبونس_ماناجير_جلب_ريسبونس` | `jfx_bridge.bridge.BridgeResponseManager.get_response` | دالة |
| `جفكس_بريدج_بريدج_بريدج_ريسيفير_ثريد` | `jfx_bridge.bridge.BridgeReceiverThread` | دالة |
| `جفكس_بريدج_بريدج_بريدج_ريسيفير_ثريد_شغّل` | `jfx_bridge.bridge.BridgeReceiverThread.run` | دالة |
| `جفكس_بريدج_بريدج_بريدج_سيرفير` | `jfx_bridge.bridge.BridgeServer` | دالة |
| `جفكس_بريدج_بريدج_بريدج_سيرفير_جلب_سيرفير_معلومات` | `jfx_bridge.bridge.BridgeServer.get_server_info` | دالة |
| `جفكس_بريدج_بريدج_بريدج_سيرفير_شغّل` | `jfx_bridge.bridge.BridgeServer.run` | دالة |
| `جفكس_بريدج_بريدج_بريدج_سيرفير_شوتدون` | `jfx_bridge.bridge.BridgeServer.shutdown` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كلوسيد_استثناء` | `jfx_bridge.bridge.BridgeClosedException` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كلينت` | `jfx_bridge.bridge.BridgeClient` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كلينت_جلب_إحصاءات` | `jfx_bridge.bridge.BridgeClient.get_stats` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كلينت_ريموت_شوتدون` | `jfx_bridge.bridge.BridgeClient.remote_shutdown` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كلينت_ريموت_يفال` | `jfx_bridge.bridge.BridgeClient.remote_eval` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كلينت_ريموت_يكسيك` | `jfx_bridge.bridge.BridgeClient.remote_exec` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كلينت_ريموت_يمبورت` | `jfx_bridge.bridge.BridgeClient.remote_import` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كلينت_ريموتيفي` | `jfx_bridge.bridge.BridgeClient.remoteify` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كوماند_هاندلير` | `jfx_bridge.bridge.BridgeCommandHandler` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كوماند_هاندلير_ثريد` | `jfx_bridge.bridge.BridgeCommandHandlerThread` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كوماند_هاندلير_ثريد_بول` | `jfx_bridge.bridge.BridgeCommandHandlerThreadPool` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كوماند_هاندلير_ثريد_بول_جلب_كوماند` | `jfx_bridge.bridge.BridgeCommandHandlerThreadPool.get_command` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كوماند_هاندلير_ثريد_بول_هاندل_كوماند` | `jfx_bridge.bridge.BridgeCommandHandlerThreadPool.handle_command` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كوماند_هاندلير_ثريد_شغّل` | `jfx_bridge.bridge.BridgeCommandHandlerThread.run` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كوماند_هاندلير_هاندل` | `jfx_bridge.bridge.BridgeCommandHandler.handle` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون` | `jfx_bridge.bridge.BridgeConn` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_أضف_ريسبونس` | `jfx_bridge.bridge.BridgeConn.add_response` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_إنشاء_هاندل` | `jfx_bridge.bridge.BridgeConn.create_handle` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_بورج_تأخير_احذف_هاندليس` | `jfx_bridge.bridge.BridgeConn.purge_delay_delete_handles` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_بويلد_بريدجيد_وبجيكت` | `jfx_bridge.bridge.BridgeConn.build_bridged_object` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_جلب_إحصاءات` | `jfx_bridge.bridge.BridgeConn.get_stats` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_جلب_بريدج_نوع` | `jfx_bridge.bridge.BridgeConn.get_bridge_type` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_جلب_سوكيت` | `jfx_bridge.bridge.BridgeConn.get_socket` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_جلب_وبجيكت_حسب_هاندل` | `jfx_bridge.bridge.BridgeConn.get_object_by_handle` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ديسيرياليز_فروم_قاموس` | `jfx_bridge.bridge.BridgeConn.deserialize_from_dict` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريليس_هاندل` | `jfx_bridge.bridge.BridgeConn.release_handle` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_إنشاء_نوع` | `jfx_bridge.bridge.BridgeConn.remote_create_type` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_استدعاء` | `jfx_bridge.bridge.BridgeConn.remote_call` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_استدعاء_نونريتورن` | `jfx_bridge.bridge.BridgeConn.remote_call_nonreturn` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_جلب` | `jfx_bridge.bridge.BridgeConn.remote_get` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_جلب_كل` | `jfx_bridge.bridge.BridgeConn.remote_get_all` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_جلب_نوع` | `jfx_bridge.bridge.BridgeConn.remote_get_type` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_ديل` | `jfx_bridge.bridge.BridgeConn.remote_del` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_شوتدون` | `jfx_bridge.bridge.BridgeConn.remote_shutdown` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_ضبط` | `jfx_bridge.bridge.BridgeConn.remote_set` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_يسينستانك` | `jfx_bridge.bridge.BridgeConn.remote_isinstance` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_يفال` | `jfx_bridge.bridge.BridgeConn.remote_eval` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_يكسيك` | `jfx_bridge.bridge.BridgeConn.remote_exec` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموت_يمبورت` | `jfx_bridge.bridge.BridgeConn.remote_import` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_ريموتيفي` | `jfx_bridge.bridge.BridgeConn.remoteify` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_سيرياليز_إلى_قاموس` | `jfx_bridge.bridge.BridgeConn.serialize_to_dict` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_سيند_بيانات` | `jfx_bridge.bridge.BridgeConn.send_data` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_سيند_كمد` | `jfx_bridge.bridge.BridgeConn.send_cmd` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_إنشاء_نوع` | `jfx_bridge.bridge.BridgeConn.local_create_type` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_استدعاء` | `jfx_bridge.bridge.BridgeConn.local_call` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_جلب` | `jfx_bridge.bridge.BridgeConn.local_get` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_جلب_كل` | `jfx_bridge.bridge.BridgeConn.local_get_all` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_جلب_نوع` | `jfx_bridge.bridge.BridgeConn.local_get_type` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_ديل` | `jfx_bridge.bridge.BridgeConn.local_del` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_شوتدون` | `jfx_bridge.bridge.BridgeConn.local_shutdown` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_ضبط` | `jfx_bridge.bridge.BridgeConn.local_set` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_يسينستانك` | `jfx_bridge.bridge.BridgeConn.local_isinstance` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_يفال` | `jfx_bridge.bridge.BridgeConn.local_eval` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_يكسيك` | `jfx_bridge.bridge.BridgeConn.local_exec` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_لوكال_يمبورت` | `jfx_bridge.bridge.BridgeConn.local_import` | دالة |
| `جفكس_بريدج_بريدج_بريدج_كون_هاندل_كوماند` | `jfx_bridge.bridge.BridgeConn.handle_command` | دالة |
| `جفكس_بريدج_بريدج_بريدج_مهلة_استثناء` | `jfx_bridge.bridge.BridgeTimeoutException` | دالة |
| `جفكس_بريدج_بريدج_بريدج_هاندل` | `jfx_bridge.bridge.BridgeHandle` | دالة |
| `جفكس_بريدج_بريدج_بريدج_هاندل_إلى_قاموس` | `jfx_bridge.bridge.BridgeHandle.to_dict` | دالة |
| `جفكس_بريدج_بريدج_بريدج_وبيراتيون_استثناء` | `jfx_bridge.bridge.BridgeOperationException` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_كالابل` | `jfx_bridge.bridge.BridgedCallable` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_مكرر` | `jfx_bridge.bridge.BridgedIterator` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_مكرر_التالي` | `jfx_bridge.bridge.BridgedIterator.next` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_مودول` | `jfx_bridge.bridge.BridgedModule` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_مودول_فيندير_لودير` | `jfx_bridge.bridge.BridgedModuleFinderLoader` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_مودول_فيندير_لودير_جد_مودول` | `jfx_bridge.bridge.BridgedModuleFinderLoader.find_module` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_مودول_فيندير_لودير_حمّل_مودول` | `jfx_bridge.bridge.BridgedModuleFinderLoader.load_module` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_مودول_فيندير_لودير_مسار_هوك_فن` | `jfx_bridge.bridge.BridgedModuleFinderLoader.path_hook_fn` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_وبجيكت` | `jfx_bridge.bridge.BridgedObject` | دالة |
| `جفكس_بريدج_بريدج_بريدجيد_يسينستانك` | `jfx_bridge.bridge.bridged_isinstance` | دالة |
| `جفكس_بريدج_بريدج_ثريدينج_TCP_سيرفير` | `jfx_bridge.bridge.ThreadingTCPServer` | دالة |
| `جفكس_بريدج_بريدج_كان_هاندل_فيرسيون` | `jfx_bridge.bridge.can_handle_version` | دالة |
| `جفكس_بريدج_بريدج_نونريتورن` | `jfx_bridge.bridge.nonreturn` | دالة |
| `جفكس_بريدج_تيست_بريدج_برينت_إحصاءات` | `jfx_bridge.test_bridge.print_stats` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج` | `jfx_bridge.test_bridge.TestBridge` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تير_دون_كلاس` | `jfx_bridge.test_bridge.TestBridge.tearDownClass` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_استثناء` | `jfx_bridge.test_bridge.TestBridge.test_exception` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_استدعاء_ارج` | `jfx_bridge.test_bridge.TestBridge.test_call_arg` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_استدعاء_كوارجس` | `jfx_bridge.test_bridge.TestBridge.test_call_kwargs` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_استدعاء_مولتي_ارجس` | `jfx_bridge.test_bridge.TestBridge.test_call_multi_args` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_استدعاء_نو_ارجس` | `jfx_bridge.test_bridge.TestBridge.test_call_no_args` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_استدعاء_ويث_ريموت_وبج` | `jfx_bridge.test_bridge.TestBridge.test_call_with_remote_obj` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_استدعاء_ويث_نص` | `jfx_bridge.test_bridge.TestBridge.test_call_with_str` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_بايتات` | `jfx_bridge.test_bridge.TestBridge.test_bytes` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_بريدجيد_جلب_نوع` | `jfx_bridge.test_bridge.TestBridge.test_bridged_get_type` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_بريدجيد_يسينستانك` | `jfx_bridge.test_bridge.TestBridge.test_bridged_isinstance` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ترويديف` | `jfx_bridge.test_bridge.TestBridge.test_truediv` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_جلب` | `jfx_bridge.test_bridge.TestBridge.test_get` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_جلب_كالابل` | `jfx_bridge.test_bridge.TestBridge.test_get_callable` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_جلب_نون_يكسيستينت` | `jfx_bridge.test_bridge.TestBridge.test_get_non_existent` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_رد_نداء` | `jfx_bridge.test_bridge.TestBridge.test_callback` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموت_يتيرابل` | `jfx_bridge.test_bridge.TestBridge.test_remote_iterable` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموت_يتيرابل_فور` | `jfx_bridge.test_bridge.TestBridge.test_remote_iterable_for` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموت_يفال` | `jfx_bridge.test_bridge.TestBridge.test_remote_eval` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموت_يفال_باد_كود` | `jfx_bridge.test_bridge.TestBridge.test_remote_eval_bad_code` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموت_يفال_كوارجس` | `jfx_bridge.test_bridge.TestBridge.test_remote_eval_kwargs` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموت_يفال_مهلة` | `jfx_bridge.test_bridge.TestBridge.test_remote_eval_timeout` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموت_ينهيريتانك` | `jfx_bridge.test_bridge.TestBridge.test_remote_inheritance` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_سام_ناميس` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_same_names` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_سيمبل_فونكتيون` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_simple_function` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_فونكتيون_ويث_ارجس` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_function_with_args` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_فونكتيون_ويث_كوارجس` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_function_with_kwargs` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_فونكتيون_ويث_يمبورتس` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_function_with_imports` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_كلاس` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_class` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_كلاس_ويث_ينهيريتانك` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_class_with_inheritance` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_مودول` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_module` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ريموتيفي_ونيندينتيد` | `jfx_bridge.test_bridge.TestBridge.test_remoteify_unindented` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_سليسينج` | `jfx_bridge.test_bridge.TestBridge.test_slicing` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_سيرياليز_ديسيرياليز_أنواع` | `jfx_bridge.test_bridge.TestBridge.test_serialize_deserialize_types` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_سيرياليز_ديسيرياليز_بايتات` | `jfx_bridge.test_bridge.TestBridge.test_serialize_deserialize_bytes` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_سيرياليز_ديسيرياليز_بريدج_وبجيكت` | `jfx_bridge.test_bridge.TestBridge.test_serialize_deserialize_bridge_object` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ضبط` | `jfx_bridge.test_bridge.TestBridge.test_set` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_طول` | `jfx_bridge.test_bridge.TestBridge.test_len` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_عشري` | `jfx_bridge.test_bridge.TestBridge.test_float` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_كالابل` | `jfx_bridge.test_bridge.TestBridge.test_callable` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_لاشيء_نتيجة` | `jfx_bridge.test_bridge.TestBridge.test_none_result` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_منطقي` | `jfx_bridge.test_bridge.TestBridge.test_bool` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_نونريتورن` | `jfx_bridge.test_bridge.TestBridge.test_nonreturn` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_نونريتورن_دويسنت_ريسبوند` | `jfx_bridge.test_bridge.TestBridge.test_nonreturn_doesnt_respond` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_نونريتورن_ماركير_ريموت` | `jfx_bridge.test_bridge.TestBridge.test_nonreturn_marker_remote` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_نونريتورن_ماركير_لوكال` | `jfx_bridge.test_bridge.TestBridge.test_nonreturn_marker_local` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_هاش` | `jfx_bridge.test_bridge.TestBridge.test_hash` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_هل_بريدجيد_وبجيكت` | `jfx_bridge.test_bridge.TestBridge.test_is_bridged_object` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_وبيراتورس` | `jfx_bridge.test_bridge.TestBridge.test_operators` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ونهاشابل` | `jfx_bridge.test_bridge.TestBridge.test_unhashable` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_ونيكود_سترينجس_فقط_وهين_ريكويريد` | `jfx_bridge.test_bridge.TestBridge.test_unicode_strings_only_when_required` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_تيست_يمبورت` | `jfx_bridge.test_bridge.TestBridge.test_import` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_ز_شوتدون` | `jfx_bridge.test_bridge.TestBridgeZZZZZZZShutdown` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_ز_شوتدون_تيست_ز_شوتدون` | `jfx_bridge.test_bridge.TestBridgeZZZZZZZShutdown.test_zzzzzz_shutdown` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_ز_شوتدون_ضبط_وب_كلاس` | `jfx_bridge.test_bridge.TestBridgeZZZZZZZShutdown.setUpClass` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_ضبط_وب_كلاس` | `jfx_bridge.test_bridge.TestBridge.setUpClass` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت` | `jfx_bridge.test_bridge.TestBridgeHookImport` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_تيست_لوكال_يمبورت` | `jfx_bridge.test_bridge.TestBridgeHookImport.test_local_import` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_تيست_هوك_يمبورت_اس` | `jfx_bridge.test_bridge.TestBridgeHookImport.test_hook_import_as` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_تيست_هوك_يمبورت_توب_ليفيل` | `jfx_bridge.test_bridge.TestBridgeHookImport.test_hook_import_top_level` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_تيست_هوك_يمبورت_دوتيد` | `jfx_bridge.test_bridge.TestBridgeHookImport.test_hook_import_dotted` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_تيست_هوك_يمبورت_فروم_سينتاكس` | `jfx_bridge.test_bridge.TestBridgeHookImport.test_hook_import_from_syntax` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_تيست_هوك_يمبورت_فورك_يمبورت` | `jfx_bridge.test_bridge.TestBridgeHookImport.test_hook_import_force_import` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_تيست_هوك_يمبورت_نونمودول` | `jfx_bridge.test_bridge.TestBridgeHookImport.test_hook_import_nonmodule` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_تيست_هوك_يمبورت_نونيكسيستينت` | `jfx_bridge.test_bridge.TestBridgeHookImport.test_hook_import_nonexistent` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_ريمبورت` | `jfx_bridge.test_bridge.TestBridgeHookImportReimport` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_ريمبورت_تيست_هوك_يمبورت_نونمودول_اجين` | `jfx_bridge.test_bridge.TestBridgeHookImportReimport.test_hook_import_nonmodule_again` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_ريمبورت_ضبط_وب_كلاس` | `jfx_bridge.test_bridge.TestBridgeHookImportReimport.setUpClass` | دالة |
| `جفكس_بريدج_تيست_بريدج_تيست_بريدج_هوك_يمبورت_ضبط_وب_كلاس` | `jfx_bridge.test_bridge.TestBridgeHookImport.setUpClass` | دالة |
| `جفكس_بريدج_تيست_بريدج_عينة_تيست_ونيندينتيد_فونكتيون` | `jfx_bridge.test_bridge.sample_test_unindented_function` | دالة |
| `جفكس_بريدج_تيست_مودول_شغّل` | `jfx_bridge.test_module.run` | دالة |
| `جفكس_بريدج_بريدج_ARGS` | `jfx_bridge.bridge.ARGS` | ثابت |
| `جفكس_بريدج_بريدج_ATTRS` | `jfx_bridge.bridge.ATTRS` | ثابت |
| `جفكس_بريدج_بريدج_BASES` | `jfx_bridge.bridge.BASES` | ثابت |
| `جفكس_بريدج_بريدج_BOOL` | `jfx_bridge.bridge.BOOL` | ثابت |
| `جفكس_بريدج_بريدج_BYTES` | `jfx_bridge.bridge.BYTES` | ثابت |
| `جفكس_بريدج_بريدج_CALL` | `jfx_bridge.bridge.CALL` | ثابت |
| `جفكس_بريدج_بريدج_CMD` | `jfx_bridge.bridge.CMD` | ثابت |
| `جفكس_بريدج_بريدج_COMMS_فيرسيون_5` | `jfx_bridge.bridge.COMMS_VERSION_5` | ثابت |
| `جفكس_بريدج_بريدج_DEL` | `jfx_bridge.bridge.DEL` | ثابت |
| `جفكس_بريدج_بريدج_DICT` | `jfx_bridge.bridge.DICT` | ثابت |
| `جفكس_بريدج_بريدج_ERROR` | `jfx_bridge.bridge.ERROR` | ثابت |
| `جفكس_بريدج_بريدج_EVAL` | `jfx_bridge.bridge.EVAL` | ثابت |
| `جفكس_بريدج_بريدج_EXEC` | `jfx_bridge.bridge.EXEC` | ثابت |
| `جفكس_بريدج_بريدج_EXPR` | `jfx_bridge.bridge.EXPR` | ثابت |
| `جفكس_بريدج_بريدج_FLOAT` | `jfx_bridge.bridge.FLOAT` | ثابت |
| `جفكس_بريدج_بريدج_GET` | `jfx_bridge.bridge.GET` | ثابت |
| `جفكس_بريدج_بريدج_GET_ALL` | `jfx_bridge.bridge.GET_ALL` | ثابت |
| `جفكس_بريدج_بريدج_ID` | `jfx_bridge.bridge.ID` | ثابت |
| `جفكس_بريدج_بريدج_INT` | `jfx_bridge.bridge.INT` | ثابت |
| `جفكس_بريدج_بريدج_KEY` | `jfx_bridge.bridge.KEY` | ثابت |
| `جفكس_بريدج_بريدج_LIST` | `jfx_bridge.bridge.LIST` | ثابت |
| `جفكس_بريدج_بريدج_MAX_سوبورتيد_COMMS_فيرسيون` | `jfx_bridge.bridge.MAX_SUPPORTED_COMMS_VERSION` | ثابت |
| `جفكس_بريدج_بريدج_MAX_فيرسيون` | `jfx_bridge.bridge.MAX_VERSION` | ثابت |
| `جفكس_بريدج_بريدج_MIN_سوبورتيد_COMMS_فيرسيون` | `jfx_bridge.bridge.MIN_SUPPORTED_COMMS_VERSION` | ثابت |
| `جفكس_بريدج_بريدج_MIN_فيرسيون` | `jfx_bridge.bridge.MIN_VERSION` | ثابت |
| `جفكس_بريدج_بريدج_NAME` | `jfx_bridge.bridge.NAME` | ثابت |
| `جفكس_بريدج_بريدج_NONE` | `jfx_bridge.bridge.NONE` | ثابت |
| `جفكس_بريدج_بريدج_OBJ` | `jfx_bridge.bridge.OBJ` | ثابت |
| `جفكس_بريدج_بريدج_REPR` | `jfx_bridge.bridge.REPR` | ثابت |
| `جفكس_بريدج_بريدج_SET` | `jfx_bridge.bridge.SET` | ثابت |
| `جفكس_بريدج_بريدج_SIZE_فورمات` | `jfx_bridge.bridge.SIZE_FORMAT` | ثابت |
| `جفكس_بريدج_بريدج_SLICE` | `jfx_bridge.bridge.SLICE` | ثابت |
| `جفكس_بريدج_بريدج_STR` | `jfx_bridge.bridge.STR` | ثابت |
| `جفكس_بريدج_بريدج_TUPLE` | `jfx_bridge.bridge.TUPLE` | ثابت |
| `جفكس_بريدج_بريدج_TYPE` | `jfx_bridge.bridge.TYPE` | ثابت |
| `جفكس_بريدج_بريدج_VALUE` | `jfx_bridge.bridge.VALUE` | ثابت |
| `جفكس_بريدج_بريدج_إنشاء_TYPE` | `jfx_bridge.bridge.CREATE_TYPE` | ثابت |
| `جفكس_بريدج_بريدج_استثناء` | `jfx_bridge.bridge.EXCEPTION` | ثابت |
| `جفكس_بريدج_بريدج_افتراضي_HOST` | `jfx_bridge.bridge.DEFAULT_HOST` | ثابت |
| `جفكس_بريدج_بريدج_افتراضي_ريسبونس_مهلة` | `jfx_bridge.bridge.DEFAULT_RESPONSE_TIMEOUT` | ثابت |
| `جفكس_بريدج_بريدج_افتراضي_سيرفير_PORT` | `jfx_bridge.bridge.DEFAULT_SERVER_PORT` | ثابت |
| `جفكس_بريدج_بريدج_بارتيال` | `jfx_bridge.bridge.PARTIAL` | ثابت |
| `جفكس_بريدج_بريدج_بريدج_بريفيكس` | `jfx_bridge.bridge.BRIDGE_PREFIX` | ثابت |
| `جفكس_بريدج_بريدج_بريدج_ريسيفير_ثريد_ERROR_ونسوبورتيد_فيرسيون` | `jfx_bridge.bridge.BridgeReceiverThread.ERROR_UNSUPPORTED_VERSION` | ثابت |
| `جفكس_بريدج_بريدج_بريدجيد` | `jfx_bridge.bridge.BRIDGED` | ثابت |
| `جفكس_بريدج_بريدج_جلوبال_بريدج_شوتدون` | `jfx_bridge.bridge.GLOBAL_BRIDGE_SHUTDOWN` | ثابت |
| `جفكس_بريدج_بريدج_ريسبوند` | `jfx_bridge.bridge.RESPOND` | ثابت |
| `جفكس_بريدج_بريدج_شوتدون` | `jfx_bridge.bridge.SHUTDOWN` | ثابت |
| `جفكس_بريدج_بريدج_فيرسيون` | `jfx_bridge.bridge.VERSION` | ثابت |
| `جفكس_بريدج_بريدج_كالابل_OBJ` | `jfx_bridge.bridge.CALLABLE_OBJ` | ثابت |
| `جفكس_بريدج_بريدج_كوارجس` | `jfx_bridge.bridge.KWARGS` | ثابت |
| `جفكس_بريدج_بريدج_ميساج` | `jfx_bridge.bridge.MESSAGE` | ثابت |
| `جفكس_بريدج_بريدج_نتيجة` | `jfx_bridge.bridge.RESULT` | ثابت |
| `جفكس_بريدج_بريدج_نوتيمبليمينتيد` | `jfx_bridge.bridge.NOTIMPLEMENTED` | ثابت |
| `جفكس_بريدج_بريدج_هاندل` | `jfx_bridge.bridge.HANDLE` | ثابت |
| `جفكس_بريدج_بريدج_يسينستانك` | `jfx_bridge.bridge.ISINSTANCE` | ثابت |
| `جفكس_بريدج_بريدج_يمبورت` | `jfx_bridge.bridge.IMPORT` | ثابت |
