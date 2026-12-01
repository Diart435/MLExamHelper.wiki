C:\Users\luter\MLExamHelper\tp_ivt_team5_2026>python -m pytest -c tests\pytest.ini tests\api\smoke\test_login_smoke.py -v

================================================= test session starts =================================================

platform win32 -- Python 3.11.9, pytest-8.3.3, pluggy-1.6.0 -- C:\Users\luter\AppData\Local\Programs\Python\Python311\python.exe

cachedir: .pytest_cache

hypothesis profile 'default'

rootdir: C:\Users\luter\MLExamHelper\tp_ivt_team5_2026\tests

configfile: pytest.ini

plugins: allure-pytest-2.13.5, anyio-4.13.0, hypothesis-6.168.4, asyncio-0.24.0, base-url-2.1.0, playwright-0.5.2, subtests-0.14.2, timeout-2.3.1, schemathesis-3.39.5

asyncio: mode=Mode.AUTO, default_loop_scope=function

timeout: 60.0s

timeout method: thread

timeout func_only: False

collected 1 item

tests\api\smoke\test_login_smoke.py::test_user_can_login ERROR [100%]

======================================================= ERRORS ========================================================

________________________________________ ERROR at setup of test_user_can_login ________________________________________

request = <SubRequest 'registered_user' for <Coroutine test_user_can_login>>

kwargs = {'api_client': <httpx.AsyncClient object at 0x000001E442EB0110>, 'registration_payload': {'email': '[qa.user.1791228385689@example.test](mailto:qa.user.1791228385689@example.test)', 'firstName': 'Иван', 'lastName': 'Иванов', 'password': 'Strong123!'}}

event_loop_fixture_id = 'event_loop'

setup = <function _wrap_async_fixture.<locals>._async_fixture_wrapper.<locals>.setup at 0x000001E442E8B240>

```
@functools.wraps(fixture)
def _async_fixture_wrapper(request: FixtureRequest, **kwargs: Any):
    func = _perhaps_rebind_fixture_func(fixture, request.instance)
    event_loop_fixture_id = _get_event_loop_fixture_id_for_async_fixture(
        request, func
    )
    event_loop = request.getfixturevalue(event_loop_fixture_id)
    kwargs.pop(event_loop_fixture_id, None)

    async def setup():
        res = await func(**_add_kwargs(func, kwargs, event_loop, request))
        return res
```

> ```
>   return event_loop.run_until_complete(setup())
> ```

....\AppData\Local\Programs\Python\Python311\Lib\site-packages\pytest_asyncio\plugin.py:366:

---

....\AppData\Local\Programs\Python\Python311\Lib\asyncio\base_events.py:654: in run_until_complete

return future.result()

....\AppData\Local\Programs\Python\Python311\Lib\site-packages\pytest_asyncio\plugin.py:363: in setup

res = await func(**_add_kwargs(func, kwargs, event_loop, request))

---

api_client = <httpx.AsyncClient object at 0x000001E442EB0110>

registration_payload = {'email': '[qa.user.1791228385689@example.test](mailto:qa.user.1791228385689@example.test)', 'firstName': 'Иван', 'lastName': 'Иванов', 'password': 'Strong123!'}

```
@pytest.fixture
async def registered_user(
    api_client: AsyncClient,
    registration_payload: dict,
):
    response = await api_client.post(
        "/api/auth/register",
        json=registration_payload,
    )
```

> ```
>   assert response.status_code in (200, 201), (
> ```

```
        f"Registration failed: "
```

```
        f"status={response.status_code}; "
        f"body={response.text!r}"
    )
```

E AssertionError: Registration failed: status=500; body='{"timestamp":"2026-10-05T19:26:25.780930095Z","status":500,"error":"Internal Server Error","message":"Internal error","path":"/api/auth/register"}'

E assert 500 in (200, 201)

E + where 500 = <Response [500 ]>.status_code

tests\conftest.py:102: AssertionError

================================================== warnings summary ===================================================

....\AppData\Local\Programs\Python\Python311\Lib\site-packages\schemathesis\generation\coverage.py:301

C:\Users\luter\AppData\Local\Programs\Python\Python311\Lib\site-packages\schemathesis\generation\coverage.py:301: DeprecationWarning: jsonschema.exceptions.RefResolutionError is deprecated as of version 4.18.0. If you wish to catch potential reference resolution errors, directly catch referencing.exceptions.Unresolvable.

ref_error: type[Exception] = jsonschema.RefResolutionError,

-- Docs: [https://docs.pytest.org/en/stable/how-to/capture-warnings.html](https://docs.pytest.org/en/stable/how-to/capture-warnings.html)

=============================================== short test summary info ===============================================

ERROR tests\api\smoke\test_login_smoke.py::test_user_can_login - AssertionError: Registration failed: status=500; body='{"timestamp":"2026-10-05T19:26:25.780930095Z","status":500,"...

============================================= 1 warning, 1 error in 1.29s =============================================

---
> Источник: Сфера.Знания, пространство «tp_ivt_team5_2026», страница №681, обновлена 2026-10-05T19:57:26.640Z
