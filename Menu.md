```html+erb
<details data-controller="bridge--menu">
  <summary data-controller="bridge--nav-button" data-action="click->bridge--menu#show">Options</summary>
  <div>
    <div data-bridge--menu-target="title">Contact Options</div>
    <div><%= link_to "Edit this contact", edit_contact_path(@contact), data: { bridge__menu_target: "item" } %></div>
    <div><%= link_to "Destroy this contact", @contact, data: { bridge__menu_target: "item", turbo_method: :delete } %></div>
  </div>
</details>
```

app/javascript/controllers/bridge/menu_controller.js

```javascript
import { BridgeComponent } from "@hotwired/strada"
import { BridgeElement } from "@hotwired/strada"

export default class extends BridgeComponent {
  static component = "menu"
  static targets = [ "title", "item" ]

  show(event) {
    if (this.enabled) {
      event.stopImmediatePropagation()
      this.notifyBridgeToDisplayMenu(event)
    }
  }

  notifyBridgeToDisplayMenu(event) {
    const title = new BridgeElement(this.titleTarget).title
    const items = this.makeMenuItems(this.itemTargets)

    this.send("display", { title, items }, message =>  {
      const selectedIndex = message.data.selectedIndex
      const selectedItem = new BridgeElement(this.itemTargets[selectedIndex])

      selectedItem.click()
    })
  }

  makeMenuItems(elements) {
    const items = elements.map((element, index) => this.menuItem(element, index))
    const enabledItems = items.filter(item => item)

    return enabledItems
  }

  menuItem(element, index) {
    const bridgeElement = new BridgeElement(element)

    if (bridgeElement.disabled) return null

    return {
      title: bridgeElement.title,
      index: index
    }
  }
}

```