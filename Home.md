
## Components

Note: 

Every atributte **ngui-model** is an **angular scope model**.
It's two way data binding.

**ngui-model** is one way data binding and it must be an object as you can see below:

e.g. 

```html 
<dropdown 
	ngui-model="$ctrl.selectedName"
  	ngui-options="{
        options: $ctrl.names,
        placeholder: 'Something',
        bordered: true
	}">
</dropdown>	
```
---

### Date Picker

```html
<datepicker ngui-model="$ctrl.date"></datepicker>
```
#### * ngui-model

| Type    | Description                                           |
|:--------|:------------------------------------------------------|
| Date	   | The component's current value.                        |

#### ngui-options

| Properties    | Type    | Description                                           |
|:------------- |:--------|:------------------------------------------------------|
| show_calendar | Boolean | Initializes the component with the calendar opened    |
| visible_date  | Date    | Placeholder data, defaults to current date            |
| isoString     | Boolean | Whether your ngui-model it's a iso string             |
| disabled      | Boolean | Whether the datepicker is disabled                    |


![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/datepicker.gif)

---

### Dropdown

```html
<dropdown 	ngui-model="$ctrl.selectedName"
	      	ngui-options="{
	            options: $ctrl.names,
	            placeholder: 'Something',
	            bordered: true
	        }"></dropdown>
```

#### * ngui-model

| Type    | Description                                           |
|:--------|:------------------------------------------------------|
| String  | The component's current value.                        |

#### ngui-options

| Properties    | Type    | Description                                           |
|:------------- |:--------|:------------------------------------------------------|
| * options     | Array   | List of posible values                                |
| placeholder   | String  | Initial text, defaults to 'Select'                    |
| opened        | Boolean | Initializes the component with the options opened     |
| bordered      | Boolean | Whether you need the dropdown looks like a select tag |
| disabled      | Boolean | Whether the dropdown is disabled                      |

| Default       | bordered    |
|:--------------|:--------|
| ![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/dropdown.gif) | ![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/dropdown_bordered.gif) |



---

### Hamburger
```html
<hamburger ngui-model="$ctrl.menuOpened"></hamburger>
```
#### Attributes
| Parameter    | Type    | Description                   |
|:------------ |:--------|:------------------------------|
| * ngui-model | String  | The component's current value |

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/hamburger.gif)

---

### List
```html
<list>
    <list-item ng-repeat="user in $ctrl.users" ngui-ondelete="$ctrl.ondelete($index)">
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
|:------------- |:-----------|:------------------------------------------------------|
| ngui-ondelete | expresion  | Function expected when you click on the delete button |

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/list.gif)

---

### Loader
```html
<loader></loader>
```
#### Attributes
Possible classes to scale it: **micro, xmicro, s, xs, m, xm, l, xl, xxl, xxxl** 

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/loading.gif)

---

### Pagination
```html
<pagination ngui-items="$ctrl.names"></pagination>
```
#### Attributes
- ngui-items: Array

| Parameter     | Type       | Description                                           |
|:------------- |:-----------|:------------------------------------------------------|
| * ngui-items    | Array      | List of items you need to sort                        |

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/pagination.png)

---

### Progress Bar
```html
<progbar ngui-model="40"></progbar>
```
#### Attributes
| Parameter     | Type       | Description                                           |
| ------------- |:-----------|:------------------------------------------------------|
| * ngui-model  | Number     | The component's current value                         |
| ngui-label    | Boolean    | Whether you need to show the progress value           |
| ngui-color    | String     | red, salmon, orange, amber, yellow, lemon, green  emerald, blue, lavender, violet, pink, black, gray |

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/progbar.png)

> with ngui-label

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/progbar_label.png)

---

### Tooltip
```html
<sometag/>
<tooltip ngui-message="Useful Tip" ngui-position="left" ngui-timeout="3"></tooltip>
```
*Place always this element after the element you want to remark.*

#### Attributes

| Parameter      | Type   | Description                     |
|:---------------|:-------|:--------------------------------|
| * ngui-message | String | Text you want to display        |
| ngui-position  | String | top, right, bottom, left        |
| ngui-timeout   | Number | Delay in seconds to fade it out |

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/tooltip_hover.gif) 

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/tooltip_top.gif) 

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/tooltip_left.gif)

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/tooltip_right.gif)

![alt tag](https://raw.githubusercontent.com/cervgon/ngui/master/images/tooltip_bottom.gif) 

---

