`class QuotesController < Dhh::Controller`
  `def index`
    `render :a_quote, noun: :winking`
  `end`
  
  `# dump_controller which show rack content`
  `def env_info`
    `ar = env.to_s.split(',')`
    `output = '';`
    `ar.each do |line|`
      `output += "#{line.to_s}" + "<br>"`
    `end`
    `output`
  `end`
`end`