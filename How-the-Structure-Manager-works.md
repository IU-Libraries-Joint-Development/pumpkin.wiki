This describes the view components involved in allowing the user to drag and drop pages around to represent structure and to then save it to the work resource.The resulting data is posted to the [controller and persisted as 'logical_order'](https://github.com/IU-Libraries-Joint-Development/pumpkin/wiki/How-Plum-persists-structure-of-member-pages).

Views:
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/views/curation_concerns/base/structure.html.erb
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/views/curation_concerns/base/_structure_node.html.erb

Javascript:
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/assets/javascripts/structure_manager.es6
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/assets/javascripts/structure_parser.es6

Stylesheets:
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/assets/stylesheets/components/structure_editor.scss