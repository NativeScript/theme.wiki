Let’s list all class names we’re providing with the theme along with a super brief description of what they do. Consider this a WIP, as eventually we’ll get this on the official documentation.

## Basics

* `h1`
* `h2`
* `h3`
* `h4`
* `h5`
* `h6`
* `body`
* `footnote`
* `text-lowercase`
* `test-uppercase`
* `text-capitalize`
* `font-weight-normal`
* `font-weight-bold`
* `font-italic`

## Padding/Margin/Spacing/Dividers

* `m-0` = `{margin:0}`
* `m-t-0` = `{margin-top:0}`
* `m-r-0` = `{margin-right:0}`
* `m-b-0` = `{margin-bottom:0}`
* `m-l-0` = `{margin-left:0}`
* `m-x-0` = `{margin-right:0;margin-left:0}`
* `m-x-auto` = `{horizontal-align: center}`
* `m-y-0` = `{margin-top:0;margin-bottom:0}`

The above pattern is identical for `padding` as well, for example

* `p-0` = `{padding:0}`
* etc.

There are options ranging from: 0, 2, 5, 10, 15, 20, 25, 30.
For example, these are applicable:

* `m-r-15` = `{margin-right:15}`
* `p-b-25` = `{padding-bottom:25}`

#### Dividers

Both can be placed on an empty `StackLayout` for a light or dark colored 100% divider line with height of 1.

* `hr-light`
* `hr-dark`


#### Utilities
* `pull-left`
* `pull-right`
* `text-primary`
* `text-muted`
* `text-danger`
* `bg-primary`
* `bg-danger`
* `img-rounded`
* `img-circle`
* `img-thumbnail`

## Buttons
* `btn`
* `btn-primary`
* `btn-outline`
* `btn-rounded-sm`
* `btn-rounded-lg`

## Forms

## Listview
* `list-group`
* `list-group-item`
* `list-group-item.active`
* `list-group-item-heading`
* `list-group-item-text`
``` xml
<ListView items="{{ sampleItems }}" class="list-group">
  <ListView.itemTemplate>
    <GridLayout class="list-group-item" rows="auto" columns="auto, *">
        <Image row="0" col="0" src="{{ imagealt }}" class="thumb img-rounded" />
        <StackLayout row="0" col="1" >
          <Label text="{{ title }}" class="list-group-item-heading" />
          <Label text="{{ content }}" textWrap="true"  class="list-group-item-text" />
        </StackLayout>
      </GridLayout>
  </ListView.itemTemplate>
</ListView>
```
``` xml
<ListView items="{{ sampleItems }}" class="list-group">
    <ListView.itemTemplate>
      <StackLayout>
          <Label class="list-group-item" text="{{ title }}"/>  
      </StackLayout>
    </ListView.itemTemplate>
  </ListView>
```

## Searchbars

## Slides

## Switches

## Progress & Activity
* `progress`
* `activity-indicator`
``` xml
<Progress class="progress" />
<ActivityIndicator class="activity-indicator" />
```

## SegmentedBar
* `segmented-bar`
``` xml
<SegmentedBar class="segmented-bar">
```

## SideDrawer

## Tabs
* `tab-view`
``` xml
<TabView class="tab-view">
```

## Themes

Document the "light" and "dark" themes and how to switch between them.