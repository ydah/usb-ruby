<h1 align="center">
  <a href="https://ydah.github.io/usb-ruby/"><img src="docs/gem.svg" width="80" alt=""></a><br>
  usb-ruby
</h1>

<p align="center">
  <a href="https://rubygems.org/gems/usb-ruby"><img src="https://img.shields.io/gem/v/usb-ruby?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/usb-ruby"><img src="https://img.shields.io/badge/Ruby-3.0%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.0"></a>
  <a href="https://github.com/ydah/usb-ruby/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/usb-ruby/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
</p>

<p align="center">
  <a href="https://ydah.github.io/usb-ruby/">Website</a> · <a href="#installation">Installation</a> · <a href="#usage">Usage</a>
</p>

`usb-ruby` is a Ruby FFI binding for libusb 1.0. It exposes the libusb API through the top-level `USB` module and does not require native extension compilation.

## Installation

Add the gem to your Gemfile:

```bash
bundle add usb-ruby
```

Or install it directly:

```bash
gem install usb-ruby
```

## Usage

```ruby
require "usb"

USB::Context.open do |context|
  context.devices.each do |device|
    descriptor = device.device_descriptor
    puts format("%03d/%03d %04x:%04x",
                device.bus_number,
                device.device_address,
                descriptor.vendor_id,
                descriptor.product_id)
  end
end
```

## Development

Run:

```bash
bundle install
bundle exec rspec
bundle exec rake install
```

## Contributing

Bug reports and pull requests are welcome at https://github.com/ydah/usb.

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
