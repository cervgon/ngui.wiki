
## Components

Note: Every atributte **ngui-model** is an **angular scope model**.
e.g. ngui-model="$ctrl.something"

### Date Picker

```html
<datepicker ngui-model="$ctrl.date"></datepicker>
```
#### Attributes

| Parameter     | Type    | Description                                      |
| --------------|:------- | :------------------------------------------------|
| * ngui-model  | Date    | The component's model. Expects a JS Date object  |
| ngui-disabled | Boolean | Whether the datepicker is disabled               |

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/datepicker.gif)

---

### Dropdown

```html
<dropdown ngui-options="$ctrl.names" ngui-placeholder="Name"></dropdown>
```
#### Attributes
- ngui-options: Scope var *(Required)*
- ngui-placeholder: String *(Required)*
- ngui-bordered, use it to make it looks like a select tag,
- ngui-disabled: Boolean

| Parameter        | Type    | Description                                           |
| ---------------- |:--------|:------------------------------------------------------|
| * ngui-model     | String  | The component's current value                         |
| * ngui-options   | Array   | List of posible values                                |
| ngui-bordered    | Boolean | Whether you need the dropdown looks like a select tag |
| ngui-disabled    | Boolean | Whether the dropdown is disabled                      |

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/dropdown.gif)
![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/dropdown_bordered.gif)

---

### Hamburger
```html
<hamburger ngui-model="$ctrl.menuOpened"></hamburger>
```
#### Attributes
| Parameter    | Type    | Description                   |
| ------------ |:--------|:------------------------------|
| * ngui-model | String  | The component's current value |

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/hamburger.gif)

---

### List
```html
<list>
    <list-item ngui-ondelete="$ctrl.ondelete($index)">
        <list-item-fold>
        	<!-- Example -->
        	Name: {{user.name}}
        </list-item-fold>
        <list-item-expand>
        	<!-- Example -->
        	<input type="text" ng-model="user.name" />
        </list-item-expand>
    </list-item>
</list>
```
#### Attributes
| Parameter     | Type       | Description                                           |
| ------------- |:-----------|:------------------------------------------------------|
| ngui-ondelete | expresion  | Function expected when you click on the delete button |

---

### Loader
```html
<loader class=""></loader>
```
#### Attributes
Possible classes to scale it: **micro, xmicro, s, xs, m, xm, l, xl, xxl, xxxl** 


---

### Pagination
```html
<pagination ngui-items="$ctrl.names"></pagination>
```
#### Attributes
- ngui-items: Array

| Parameter     | Type       | Description                                           |
| ------------- |:-----------|:------------------------------------------------------|
| ngui-items    | Array      | List of items you need to sort                        |

---

### Progress Bar
```html
<progbar ngui-model="40"></progbar>
```
#### Attributes
| Parameter     | Type       | Description                                           |
| ------------- |:-----------|:------------------------------------------------------|
| * ngui-model  | Number > 0 | The component's current value                         |
| ngui-label    | Boolean    | Whether you need to show the progress value           |
| ngui-color    | String     | red, salmon, orange, amber, yellow, lemon, green, emerald, blue, lavender, violet, pink, black, gray |

---

### Tooltip
```html
<some_element_you_want_to_remark/>
<tooltip ngui-message="Useful Tip" ngui-position="left" ngui-timeout="3"></tooltip>
```
*Place always this element after the element you want to remark.*

#### Attributes
- ngui-message: String,
- ngui-position: top, right, bottom, left,
- ngui-timeout: Seconds

| Parameter      | Type       | Description                     |
| ---------------|:-----------|:--------------------------------|
| * ngui-message | String     | Text you want to display        |
| ngui-position  | String     | top, right, bottom, left        |
| ngui-timeout   | Number > 0 | Delay in seconds to fade it out |

---

