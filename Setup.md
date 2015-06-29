# Tạo 1 engine  mới với Rails: 

    rails plugin new subscribem --full --mountable \--dummy-path spec/dummy --skip-test-unit

Trong đó spec/dummy chứa 1 dummy app phục vụ cho việc test engine. 
# Setup môi trường test: 

Sau khi engine subscribem được sinh ra, trong folder subscribem ngoài file   `Gemfile` sẽ tồn tại file  `subscribem.gemspec`. Sửa nội dung  `subscribem.gemspec` như file dưới: 

```
$:.push File.expand_path("../lib", __FILE__)

# Maintain your gem's version:
require "subscribem/version"

# Describe your gem and declare its dependencies:
Gem::Specification.new do |s|
  s.name        = "subscribem"
  s.version     = Subscribem::VERSION
  s.authors     = ["Chung Tran"]
  s.email       = ["huychungtran@gmail.com"]
  s.homepage    = "TODO"
  s.summary     = "TODO: Summary of Subscribem."
  s.description = "TODO: Description of Subscribem."
  s.license     = "MIT"

  s.files = Dir["{app,config,db,lib}/**/*", "MIT-LICENSE", "Rakefile", "README.rdoc"]

  s.add_dependency "rails", "~> 4.2.1"

  s.add_development_dependency "sqlite3"
  s.add_development_dependency "rspec-rails", "3.0.1"
  s.add_development_dependency "capybara", "2.3.0"

end
```