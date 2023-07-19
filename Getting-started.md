# Installing the package

## Alpha 2 0.0.1 pre-release

Because the package is still in the alpha-phase, there is not release on pypi.org. The only way to install the package is by using the pre-release 0.0.1-alpha. It can be installed via pip by using the following command:
```pip install git+https://github.com/201st-Luka/PyClasher.git@v0.0.1-alpha2```

---

# Using the package

To use the Python Package, you have to type the following import statement:

```py
import pyclasher
```

---

## Setting up the request client

The first step to use the requests is by creating a `PyClasherClient`. This _client_ collects the information for requesting like tokens, the number of requests per second and the timeout for requests (if the requests take more than a specified time, the request is cancelled).

Example:
```py
import pyclasher


clash_of_clans_api_token = "your ClashOfClans API token"

pyclasher_client = pyclasher.PyClasherClient(
    clash_of_clans_api_token,
    requests_per_second=5,
    request_timeout=30,
    logger=None
)
```

PyClasherClient takes 5 arguments:
- `tokens` - the ClashOfClans API, it can take only one string or an iterable of strings (to use multiple tokens, so more requests can run in parallel)
- `requests_per_second` - the number of requests per second, this must be a positive integer different from 0, default is 5
- `request_timeout` - the timeout in seconds for requests (default is 30 seconds)
- `logger` - the logger used for logging the package
- `swagger_url` - the URL where the requests are requested to

### Logging in via email and password

It is also possible to initialise a `PyClasherClient` with the login data of the ClashOfClans developer portal. This uses the login API and is totally secure. The login information is not shared with anyone else. 

This is useful for testing purpose because you do not have to change the IP addresses manually.

**ATTENTION**: The retrieved tokens are only valid for 3599 seconds, so they are invalid if a session of one hour expires.

Example in non-asynchonous context:
```py
import pyclasher

clash_of_clans_dev_portal_email = "your.email@example.com"
clash_of_clans_dev_portal_password = "yOuR_pAsSwOrD"


pyclasher_client = pyclasher.PyClasherClient.from_login(
    clash_of_clans_dev_portal_email,
    clash_of_clans_dev_portal_password,
    login_count=3
)
```

Example in asynchronous context:
```py
import asyncio

import pyclasher


clash_of_clans_dev_portal_email = "your.email@example.com"
clash_of_clans_dev_portal_password = "yOuR_pAsSwOrD"

loop = asyncio.new_event_loop()


async def create_client():
    return await pyclasher.PyClasherClient.from_login(
        clash_of_clans_dev_portal_email,
        clash_of_clans_dev_portal_password,
        login_count=3
    )


pyclasher_client = loop.run_until_complete(create_client())
```

`pyclasher.PyClasherClient.from_login(...)` takes similar arguments to the `PyClasherClient` with the exception that the tokens are replaced by the email and password fields. There is one extra option: `login_count` - it is used to log in multiple times to the ClashOfClans developer portal to retrieve multiple tokens so multiple requests can be executed in parallel.

It can be used in non-asynchronous and asynchronous context. The only difference is that `pyclasher.PyClasherClient.from_login(...)` has to be awaited in asynchronous context and uses the running event loop instead of creating one.

---

## Making the first request

The requests are located in the sub package `pyclasher.requests` but they are also available in the main package. All the requests are following the same principles. The Request class takes values that are required for the request and the request can be done using the `request()` method on the request class. Asynchronous and non asynchronous contexts are available. 

But before requesting, the `PyClasherClient` has to be started. 

**ATTENTION**: The context must be the same where you execute the requests and where you start the client. If you use the asynchronous context, the event loop for starting the client must be the same as for executing the requests. Otherwise an infinite loop may occur because the aiohttp.ClientSession needs to run in the same event loop.

Example in non-asynchronous context:
``py
import pyclasher

...

clan = pyclasher.ClanRequest("#example").request()

print(clan.name)
print(clan.member_list)
```

Example in asynchronous context:
``py
import pyclasher

...

with pyclasher_client:
    clan = pyclasher.ClanRequest("#example").request()

print(clan.name)
print(clan.member_list)
```

Example in asynchronous context:
```py
import pyclasher

...

loop.run_until_complete(pyclasher_client.start())


async def retrieve_clan(tag):
    return await pyclasher.ClanRequest(tag).request()


clan = loop.run_until_complete(retrieve_clan("#example"))

print(clan.name)
for member in clan.member_list:
    print(member.name)


loop.run_until_complete(pyclasher_client.close())
```

---

# Help

The package is still in development. Bugs, errors, ... can occur. Please report everything to the developers. You can use [Discord](discord.gg/6YREXHvRVP) or the GitHub issues.

If you need any help you can also use those channels to get help.

---

Thank you for reading and using my package