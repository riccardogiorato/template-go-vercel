# template-go-vercel

[![](/public/cover.jpg)](https://template-go-api.vercel.app/)

a template to get started with Go / Golang on Vercel!

Serverless Functions running on Vercel: https://template-go-api.vercel.app/

## Getting Started

1. Clone the repository from here: https://github.com/riccardogiorato/template-go-vercel
2. Do "pnpm install" to install dependencies
3. Do "pnpm setup" to login and link your Vercel account to this project
4. Type "pnpm start" or "pnpm vercel dev" to start running your Go serverless functions locally!

## Rendering HTML

The `api/` folder includes a small `api/html.go` example that writes an HTML string straight to the response — the quickest way to serve HTML from a Go function.

If you want to render real Go templates (`html/template`), avoid loading them from disk with a relative glob such as gin's `app.LoadHTMLGlob("templates/*")` or `template.ParseGlob("templates/*")`. The glob is resolved against the working directory the binary is *run from*, not the directory of the `.go` file — so once your handler is compiled into a standalone serverless function and started from a different working directory, the parse panics:

```
panic: html/template: pattern matches no files: `templates/*`
```

Compile the templates into the binary instead, with `//go:embed` (Go 1.16+, and this template uses Go 1.24):

```go
package handler

import (
	"embed"
	"html/template"
	"net/http"
)

//go:embed templates/*
var templateFS embed.FS

var tmpl = template.Must(template.ParseFS(templateFS, "templates/*"))

func Render(w http.ResponseWriter, r *http.Request) {
	tmpl.ExecuteTemplate(w, "index.html", struct{ Title string }{"Go on Vercel"})
}
```

Keep your template files (e.g. `index.html`) in a `templates/` directory next to the handler file. Because `//go:embed` bakes them into the compiled binary, they load correctly from any working directory the function runs from.

## Article

You can find a written version here: [medium.com/geekculture/getting-started-with-go-on-vercel-a6125de4b868](https://medium.com/geekculture/getting-started-with-go-on-vercel-a6125de4b868?source=friends_link&sk=e6aa8ab4808d6f4f2c9fcadee006940e)

## Credits

[Created by @riccardogiorato](https://github.com/riccardogiorato/template-go-vercel)
