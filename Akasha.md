### Description:

**The ``Akasha`` class allows you to add an akasha rating icon to your card, return character stats, and update stats on the ``Akasha System`` website**

***

### How to use:

>**Akash class takes only 1 argument: ``UID``**

<details>
<summary>Get user character statistics</summary>

``` python
from enkacard import encbanner
import asyncio

async def card():
    uid = "811455610"
    akasha = encbanner.Akasha(uid = uid)
    result = await akasha.get_stats(chart_id= 10000052)
    
    return result

result = asyncio.run(card()) 

print(result)
```
</details>

<details>
<summary>Update statistics on Akasha System</summary>

``` python
from enkacard import encbanner
import asyncio

async def card():
    uid = "811455610"
    akasha = encbanner.Akasha(uid = uid)
    await akasha.refresh()

result = asyncio.run(card()) 

print(result)
```
</details>