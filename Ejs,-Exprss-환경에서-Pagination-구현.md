## ✔️ 목표

→ Ejs, Exprss 환경에서 Pagination 구현하기

### 0. Pagination이란?

→ 아래 사진처럼 페이지를 구현하는 것

→ 한 페이지에 원하는 게시글 수를 보여줄 수 있음

![image](https://user-images.githubusercontent.com/60457112/104276658-ae660700-54e8-11eb-9481-9dc729949848.png)


### 1. Controller 작성

→ **pageNum** : 현재 페이지 위치

→ **PER_PAGE** : 한 페이지에 들어갈 게시글의 총 개수

→ **offset** : 해당 페이지의 게시글이 몇번째 게시글인지 여부

(예를 들어 한 페이지에 5개가 들어간다면, 2번째 페이지의 offset은 5)

```jsx
exports.manageEquipment = async (req, res, next) => {
    try{
        const pageNum = req.query?.page || 1;
        const searchWord = req.query?.search || '';

        const offset = pageNum > 1 ? PER_PAGE*(pageNum-1) : 0
        const equipmentsCount = await AdminService.getEquipmentsLength({ searchWord })
        const equipments = await AdminService.getEquipmentLists({offset, searchWord})

        res.render('./adminpage/equipment-manage',{
            equipments,
            pageNum,
            totalPage : parseInt(equipmentsCount/PER_PAGE)+1,
            searchWord
        })
    }
    catch(error){
        next(error)
    }
}
```

### 2. Sequelize query문 작성

→ sequelize에는 자체적으로 **offset**과, **limit** 기능을 제공해줌

→ **offset** : 몇 번째부터 조회할 것인지 여부

→ **limit** : 조회할 개수

```jsx
static getEquipmentLists({ offset,searchWord }) {
    return equipment_detail
      .findAll({
        include: [
          { 
            model: equipment,
            where : {
              name: {
                [sequelize.Op.like]: "%" + searchWord + "%", 
              },
            },
            order: [
              ['name','ASC'],
            ],
          }             
        ],
				// 여기가 핵심!
        offset: offset,
        limit: PER_PAGE
      })
      .then((results) => {
        return results;
      })
      .catch((err) => {
        return err;
      });
  }
```

### 3. ejs 작성

→ express에서 넘겨준 변수를 for문을 통해 출력해줌!

```ejs
<ul class="pagination">
        <li>
            <% if(pageNum == 1) { %>
                <span>&laquo; prev</span>
            <% } else { %>
                <a href="?page=<%= parseInt(pageNum)-1 %>&search=<%= searchWord %>">&laquo; prev</a>
            <% } %>
        </li>
        <% for (let page=1; page<totalPage+1; page++) { %>
            <li>
                <a href="?page=<%= page%>&search=<%= searchWord %>" class="page <%= pageNum == page ? 'active' : '' %>" > <%= page %> </a>
            </li>
        <% } %>
        <li>
            <% if(pageNum == totalPage) { %>
                <span>next &raquo;</span>
            <% } else { %>
                <a href="?page=<%= parseInt(pageNum)+1 %>&search=<%= searchWord %>">next &raquo;</a>
            <% } %>
        </li>
    </ul>
```

### 4. 결과
![image](https://user-images.githubusercontent.com/60457112/104276642-a5753580-54e8-11eb-9861-382a63d9c7e6.png)
