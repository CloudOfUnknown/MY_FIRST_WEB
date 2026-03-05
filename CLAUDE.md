# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A beginner's static HTML website with no build tools, no CSS, and no JavaScript. Pure HTML only.

## Structure

- `index.html` — main landing page ("나의 첫 웹페이지"), links to tutorial
- `tutorial.html` — HTML learning tutorial page, links back to index
- `style.css` — shared stylesheet used by both pages

## Conventions

- Language: Korean (한국어)
- Both pages share `style.css` via `<link rel="stylesheet" href="style.css">`
- Content is wrapped in `<div class="container">` for centered card layout
- Navigation links use `<div class="nav-link">` for bottom spacing
- Pages link to each other: index → tutorial, tutorial → index
