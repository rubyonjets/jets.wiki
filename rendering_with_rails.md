# Best I could do fow now.
require 'action_controller'
ActionController::Base.append_view_path("app/views")
renderer = ActionController::Base.renderer
renderer.render template: "posts/index"

# Limit is that partial "name" # doesnt work unless you specific folder too.
# Limit is that partial "posts/name" where posts/_name.html.erb is the partial file

############

require 'action_pack'
require 'action_controller'
class PostsController < ActionController::Base; end
PostsController.append_view_path("app/views")
PostsController.render action: "index"

#############
# require 'action_pack'
require "byebug"

require 'action_controller'
ActionController::Base.append_view_path("app/views")
renderer = ActionController::Base.renderer
renderer.render template: "posts/index"


require 'action_controller'
ActionController::Base.append_view_path("app/views")
renderer = ActionController::Base.renderer.new(
  'action_dispatch.request.path_parameters' => {
    controller: 'posts',
    action:     'index' }
)
renderer.render inline: '<%= 2 %>'

require 'action_controller'
ActionController::Base.append_view_path("app/views")
renderer = ActionController::Base.renderer.new(
    controller: 'comments',
    action:     'index'
)
renderer.render action: "index"

# hack work
self.lookup_context.prefixes.unshift("posts_controller")

#############
renderer = ActionController::Base.renderer
renderer.render template "test"

PostsController.render action: "index"

renderer = ActionController::Base.renderer
renderer.render


content  = renderer.render template: 'ruby_template'
>> content  = renderer.render template: 'ruby_template'
