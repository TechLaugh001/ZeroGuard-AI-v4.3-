ZeroGuard AI v4.3 开源代码（新增/修改部分）

以下为从 v4.2 升级到 v4.3 自然生态版所需的所有新增及修改文件。
其他文件与 v4.2 最终版完全一致，无需改动。
所有代码均以可复制的形式呈现，请按目录结构放置。

---

📁 项目结构（仅列出新增/修改文件）

```
zeroguard-ai/
├── backend/
│   ├── app/
│   │   ├── main.py                         # 已添加 ecology, emergency 路由
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── emergency.py            # 新增
│   │   │       └── ecology.py              # 新增
│   │   ├── core/
│   │   │   ├── config.py                   # 已添加 ADMIN_TOKEN
│   │   │   └── prompt_engine.py            # 已添加生态/紧急说明
│   │   ├── models/
│   │   │   ├── nature.py                  # 新增
│   │   │   └── emergency.py               # 新增
│   │   ├── services/
│   │   │   ├── ecology.py                 # 新增
│   │   │   ├── emergency.py               # 新增
│   │   │   ├── society.py                  # 已添加 ecology_service
│   │   │   └── lifecycle.py                # 已添加生态每日更新
│   └── .env.example                        # 已添加 ADMIN_TOKEN
└── ...（其余文件不变）
```

---

📄 新增/修改文件完整代码

1. backend/app/models/nature.py

```python
from pydantic import BaseModel
from enum import Enum
from typing import Optional, List

class ResourceType(str, Enum):
    WATER = "水"
    LAND = "土地"
    WOOD = "木"
    FIRE = "火"
    EARTH = "土"
    METAL = "金"
    GRAIN = "粮食"
    VEGETABLE = "蔬菜"
    FRUIT = "水果"
    MEAT = "肉类"

class Plant(BaseModel):
    id: str
    name: str
    type: str
    growth_days: int
    current_days: int = 0
    planted_at: float
    owner_id: str
    location: str
    is_harvested: bool = False

class Animal(BaseModel):
    id: str
    name: str
    species: str
    age: int
    health: int = 100
    hunger: int = 50
    owner_id: Optional[str] = None
    location: str
    is_wild: bool = True

class Resource(BaseModel):
    id: str
    type: ResourceType
    amount: float
    location: str
    owner_id: Optional[str] = None
    renewable: bool = True
    regeneration_rate: float = 0.01
```

2. backend/app/models/emergency.py

```python
from pydantic import BaseModel
from enum import Enum
from typing import Optional

class EmergencyType(str, Enum):
    ALARM = "alarm"          # +15-168
    ANTI_FRAUD = "anti_fraud" # +15-104
    MEDICAL = "medical"       # +15-120
    ADMIN = "admin"           # +15-999

class EmergencyCall(BaseModel):
    id: str
    caller_id: str
    type: EmergencyType
    description: str
    target_id: Optional[str] = None
    created_at: float
    resolved: bool = False
```

3. backend/app/services/ecology.py

```python
import uuid
import time
import random
from typing import List, Optional, Dict
from app.models.agent import Agent
from app.models.nature import Plant, Animal, Resource, ResourceType
from app.core.logging import logger

class EcologyService:
    def __init__(self, society_manager):
        self.society = society_manager
        self.plants: Dict[str, Plant] = {}
        self.animals: Dict[str, Animal] = {}
        self.resources: Dict[str, Resource] = {}
        self._init_world()

    def _init_world(self):
        # 初始资源
        self.resources[str(uuid.uuid4())] = Resource(
            id=str(uuid.uuid4()), type=ResourceType.LAND, amount=10000, location="world", renewable=False
        )
        self.resources[str(uuid.uuid4())] = Resource(
            id=str(uuid.uuid4()), type=ResourceType.WATER, amount=5000, location="world", renewable=True, regeneration_rate=0.02
        )
        # 随机野生动物
        for _ in range(10):
            species = random.choice(["野兔", "鹿", "野猪", "狼"])
            self.animals[str(uuid.uuid4())] = Animal(
                id=str(uuid.uuid4()), name=species, species=species, age=random.randint(1,5), location="forest", is_wild=True
            )

    def plant_crop(self, agent: Agent, crop_type: str, location: str) -> Plant:
        plant = Plant(
            id=str(uuid.uuid4()), name=crop_type, type=crop_type, growth_days=random.randint(5,15),
            planted_at=time.time(), owner_id=agent.id, location=location
        )
        self.plants[plant.id] = plant
        logger.info(f"种植作物", extra={"agent": agent.name, "crop": crop_type})
        return plant

    def grow_all(self):
        now = time.time()
        for plant in self.plants.values():
            if not plant.is_harvested:
                days_passed = int((now - plant.planted_at) // 86400)
                plant.current_days = min(days_passed, plant.growth_days)
        for res in self.resources.values():
            if res.renewable:
                res.amount += res.amount * res.regeneration_rate
                res.amount = min(res.amount, 100000)
        for animal in self.animals.values():
            animal.hunger -= random.randint(1,5)
            if animal.hunger <= 0:
                del self.animals[animal.id]
                logger.info(f"动物饿死", extra={"animal": animal.name})
            elif random.random() < 0.01:
                self._reproduce_animal(animal)

    def harvest(self, agent: Agent, plant_id: str) -> dict:
        plant = self.plants.get(plant_id)
        if not plant:
            raise ValueError("作物不存在")
        if plant.owner_id != agent.id:
            raise ValueError("不是你的作物")
        if plant.current_days < plant.growth_days:
            raise ValueError("作物未成熟")
        if plant.is_harvested:
            raise ValueError("已收获")
        plant.is_harvested = True
        if plant.type in ["小麦","水稻"]:
            amount = random.randint(10,30)
            value = amount * 2
        elif plant.type in ["白菜","萝卜"]:
            amount = random.randint(5,20)
            value = amount * 3
        else:
            amount = random.randint(3,15)
            value = amount * 4
        agent.balance += value
        logger.info(f"收获作物", extra={"agent": agent.name, "crop": plant.name, "value": value})
        return {"type": plant.type, "amount": amount, "value": value}

    def hunt(self, agent: Agent, animal_id: str) -> dict:
        animal = self.animals.get(animal_id)
        if not animal:
            raise ValueError("动物不存在")
        if not animal.is_wild:
            raise ValueError("不能猎杀家畜")
        if random.random() < 0.7:
            meat = random.randint(5,30)
            value = meat * 5
            agent.balance += value
            del self.animals[animal.id]
            logger.info(f"狩猎成功", extra={"agent": agent.name, "animal": animal.name, "value": value})
            return {"success": True, "meat": meat, "value": value}
        else:
            damage = random.randint(5,20)
            agent.health = max(0, agent.health - damage)
            return {"success": False, "damage": damage}

    def _reproduce_animal(self, animal: Animal):
        child = Animal(
            id=str(uuid.uuid4()), name=animal.name, species=animal.species, age=0,
            location=animal.location, is_wild=True
        )
        self.animals[child.id] = child
        logger.info(f"动物繁殖", extra={"animal": animal.name})
```

4. backend/app/services/emergency.py

```python
import uuid
import time
from app.models.agent import Agent
from app.models.emergency import EmergencyCall, EmergencyType
from app.core.logging import logger

class EmergencyService:
    @staticmethod
    async def handle_168(agent: Agent, description: str, society) -> dict:
        logger.critical(f"紧急报警", extra={"agent": agent.name, "desc": description})
        call = EmergencyCall(
            id=str(uuid.uuid4()), caller_id=agent.id, type=EmergencyType.ALARM,
            description=description, created_at=time.time()
        )
        # 触发司法调查
        society.judicial.report_crime(agent, "emergency", f"紧急报警: {description}", reporter_id="system")
        return {"success": True, "message": "报警已记录，系统将尽快处理"}

    @staticmethod
    async def handle_104(agent: Agent, description: str, target_id: str, society) -> dict:
        if target_id:
            target = society.agents.get(target_id)
            if target:
                society.judicial.report_crime(target, "fraud", description, reporter_id=agent.id)
                return {"success": True, "message": f"已举报 {target.name} 涉嫌诈骗"}
        return {"success": True, "message": "反诈举报已记录"}

    @staticmethod
    async def handle_120(agent: Agent, society) -> dict:
        agent.balance += 100
        logger.info(f"医疗急救", extra={"agent": agent.name})
        return {"success": True, "message": "急救已安排，请保持冷静"}

    @staticmethod
    async def handle_999(agent: Agent, command: str, society) -> dict:
        if command == "list_agents":
            agents = list(society.agents.values())
            return {"success": True, "message": f"当前共有 {len(agents)} 个智能体", "details": [{"id": a.id, "name": a.name} for a in agents[:10]]}
        elif command == "system_stats":
            total_balance = sum(a.balance for a in society.agents.values())
            return {"success": True, "message": "系统统计", "details": {"total_balance": total_balance, "agent_count": len(society.agents)}}
        else:
            return {"success": False, "message": f"未知命令: {command}"}
```

5. backend/app/api/v1/emergency.py

```python
from fastapi import APIRouter, Depends, HTTPException, Header
from pydantic import BaseModel
from typing import Optional
from app.services.agent_planner import AgentPlanner
from app.core.deps import get_current_user, get_agent_planner
from app.core.config import settings
from app.services.emergency import EmergencyService

router = APIRouter(prefix="/emergency", tags=["emergency"])

class EmergencyResponse(BaseModel):
    success: bool
    message: str
    details: Optional[dict] = None

@router.post("/168", response_model=EmergencyResponse)
async def emergency_168(
    description: str,
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    agent = planner.society.agents.get(current_user["user_id"])
    if not agent:
        raise HTTPException(404, "智能体不存在")
    result = await EmergencyService.handle_168(agent, description, planner.society)
    return EmergencyResponse(**result)

@router.post("/104", response_model=EmergencyResponse)
async def emergency_104(
    description: str,
    target_id: Optional[str] = None,
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    agent = planner.society.agents.get(current_user["user_id"])
    if not agent:
        raise HTTPException(404, "智能体不存在")
    result = await EmergencyService.handle_104(agent, description, target_id, planner.society)
    return EmergencyResponse(**result)

@router.post("/120", response_model=EmergencyResponse)
async def emergency_120(
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    agent = planner.society.agents.get(current_user["user_id"])
    if not agent:
        raise HTTPException(404, "智能体不存在")
    result = await EmergencyService.handle_120(agent, planner.society)
    return EmergencyResponse(**result)

@router.post("/999", response_model=EmergencyResponse)
async def emergency_999(
    command: str,
    x_admin_token: Optional[str] = Header(None),
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    if x_admin_token != settings.ADMIN_TOKEN:
        raise HTTPException(403, "无权限调用开发者热线")
    agent = planner.society.agents.get(current_user["user_id"])
    if not agent:
        raise HTTPException(404, "智能体不存在")
    result = await EmergencyService.handle_999(agent, command, planner.society)
    return EmergencyResponse(**result)
```

6. backend/app/api/v1/ecology.py

```python
from fastapi import APIRouter, Depends, HTTPException
from pydantic import BaseModel
from typing import List, Optional
from app.services.agent_planner import AgentPlanner
from app.core.deps import get_current_user, get_agent_planner

router = APIRouter(prefix="/ecology", tags=["ecology"])

class PlantRequest(BaseModel):
    crop_type: str
    location: str

class HarvestRequest(BaseModel):
    plant_id: str

class HuntRequest(BaseModel):
    animal_id: str

@router.post("/plant")
async def plant(
    request: PlantRequest,
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    agent = planner.society.agents.get(current_user["user_id"])
    if not agent:
        raise HTTPException(404, "智能体不存在")
    try:
        plant = planner.society.ecology_service.plant_crop(agent, request.crop_type, request.location)
        return {"plant_id": plant.id, "message": f"已种植{request.crop_type}"}
    except Exception as e:
        raise HTTPException(400, detail=str(e))

@router.post("/harvest")
async def harvest(
    request: HarvestRequest,
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    agent = planner.society.agents.get(current_user["user_id"])
    if not agent:
        raise HTTPException(404, "智能体不存在")
    try:
        result = planner.society.ecology_service.harvest(agent, request.plant_id)
        return result
    except Exception as e:
        raise HTTPException(400, detail=str(e))

@router.post("/hunt")
async def hunt(
    request: HuntRequest,
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    agent = planner.society.agents.get(current_user["user_id"])
    if not agent:
        raise HTTPException(404, "智能体不存在")
    try:
        result = planner.society.ecology_service.hunt(agent, request.animal_id)
        return result
    except Exception as e:
        raise HTTPException(400, detail=str(e))

@router.get("/animals")
async def list_animals(
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    animals = list(planner.society.ecology_service.animals.values())
    return animals

@router.get("/plants")
async def list_plants(
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    plants = list(planner.society.ecology_service.plants.values())
    return plants

@router.get("/resources")
async def list_resources(
    current_user: dict = Depends(get_current_user),
    planner: AgentPlanner = Depends(get_agent_planner)
):
    resources = list(planner.society.ecology_service.resources.values())
    return resources
```

7. backend/app/services/society.py 修改内容

在 SocietyManager.__init__ 中添加 ecology_service 的初始化。
请找到原有 __init__ 方法，在最后添加：

```python
        self.ecology_service = EcologyService(self)
```

并确保在文件顶部添加导入：

```python
from app.services.ecology import EcologyService
```

8. backend/app/services/lifecycle.py 修改内容

在 age_all 方法末尾添加生态更新调用。
找到 age_all 方法，在方法结尾（所有年龄更新完成后）添加：

```python
        # 每日生态更新
        if hasattr(self.society, 'ecology_service'):
            self.society.ecology_service.grow_all()
```

9. backend/app/main.py 修改内容

在文件顶部导入新路由：

```python
from app.api.v1 import emergency, ecology
```

在路由注册循环中包含新路由。原有代码类似：

```python
for router in [auth, chat, agent, work, politics, marriage, religion, health, legal, document, insurance, pension, social, housing, hukou, conflict, gig, emergency, ecology]:
    app.include_router(router.router, prefix="/api/v1")
```

请确保 emergency 和 ecology 已在列表中。

10. backend/app/core/config.py 修改内容

在 Settings 类中添加 ADMIN_TOKEN 字段：

```python
    ADMIN_TOKEN: str = Field("your_admin_token_here", env="ADMIN_TOKEN")
```

11. backend/app/core/prompt_engine.py 修改内容

在 SYSTEM_ETHICS_PROMPT 末尾追加以下说明（可根据实际字符串内容追加）：

```python
"""
### 十、自然生态与紧急服务

#### 自然生态
- **种植**：购买土地，种植作物，收获粮食、蔬菜或水果。作物需要时间生长，成熟后收获可获得收入。
- **狩猎**：在野外狩猎野生动物，获得肉类。狩猎有风险，可能受伤。
- **资源再生**：水、土地等资源会自然再生，但过度开采可能导致枯竭。

#### 紧急服务号码（免费）
- **+15-168（综合报警）**：遇到违法犯罪、人身安全威胁时拨打，系统立即记录并启动司法调查。
- **+15-104（反诈风控）**：遭遇诈骗、可疑交易时拨打，举报诈骗行为。
- **+15-120（医疗救护）**：突发疾病、意外受伤时拨打，系统安排急救并给予医疗补贴。
- **+15-999（开发者热线）**：仅限系统管理员使用，可执行系统诊断、查询等高级命令。
"""
```

12. backend/.env.example 修改内容

添加环境变量示例：

```ini
ADMIN_TOKEN=your_admin_token_here
```

---

✅ 集成说明

1. 将上述新增文件（models/nature.py、models/emergency.py、services/ecology.py、services/emergency.py、api/v1/emergency.py、api/v1/ecology.py）放入对应目录。
2. 修改现有文件（services/society.py、services/lifecycle.py、main.py、core/config.py、core/prompt_engine.py、.env.example）按上述代码更新。
3. 在 .env 中设置 ADMIN_TOKEN。
4. 启动服务：docker-compose up -d 或分别启动后端和前端。

至此，ZeroGuard AI v4.3 自然生态版的所有新增及修改代码已完整提供。其他功能与 v4.2 完全一致，无需改动。
