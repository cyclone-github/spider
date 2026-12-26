[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=spider&theme=gruvbox)](https://github.com/cyclone-github/spider)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/spider.svg)](https://github.com/cyclone-github/spider/issues)
[![License](https://img.shields.io/github/license/cyclone-github/spider.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/spider.svg)](https://github.com/cyclone-github/spider/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/cyclone-github/spider.svg)](https://pkg.go.dev/github.com/cyclone-github/spider)
[![CI](https://github.com/cyclone-github/spider/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/spider/actions/workflows/deps-ci.yml)

# Spider - Web Crawler and Wordlist Generator

Spider is a web crawler and local text processor written in Go that generates frequency-sorted wordlists and n-grams.

Spider can crawl a website or process a local text file. Users can customize the crawl depth, request delay, URL timeout, output file, frequency sorting and n-gram lengths. This makes Spider useful for web scraping and creating targeted wordlists for password recovery tools such as hashcat and John the Ripper.

Since Spider is written in Go, compiled releases do not require any additional libraries or runtime dependencies.

*Spider just works.*

## Installation

Spider can be downloaded as a ready-to-use executable or compiled from source code using Go.

### Option 1: Download the latest release (recommended for most users)

Download:

https://github.com/cyclone-github/spider/releases/latest

### Option 2: Install the latest stable release using Go

If you have Go installed, the following command will automatically download, compile and install the latest stable release of Spider:

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/spider@latest
```

### Option 3: Install the latest development version using Go

If you want the newest features and improvements before they are officially released, use the following command to download, compile and install Spider directly from the repository's main branch:

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/spider@main
```

## Features

- Crawl websites and generate targeted wordlists
- Process local text files
- Generate configurable n-grams
- Sort output by frequency
- Configure website crawl depth
- Configure the delay between HTTP requests
- Configure the URL request timeout
- Filter crawled URLs by keyword
- Filter processed page content by keyword
- Set a custom HTTP user-agent
- Set a custom output filename
- Display crawl, processing, memory and runtime statistics
- Produce deduplicated wordlists
- Run as a standalone compiled binary without additional runtime dependencies

## Modes

Spider supports two operating modes:

- **URL mode** (`-url`): Crawl a website and create a wordlist or n-grams.
- **File mode** (`-file`): Process a local text file and create a wordlist or n-grams.

Frequency sorting is optional in both modes.

## Spider URL Mode

URL mode crawls a specified website and generates a wordlist from the page content.

### URL mode example

```bash
spider -url 'https://github.com/hashpwn' -crawl 2 -delay 20 -sort -ngram 1-3 -timeout 10 -url-match 'hashpwn' -text-match 'hashpwn' -o hashpwn_spider.txt -agent 'foobar agent'
```

Example output:

```text
 ------------------
| Cyclone's Spider |
 ------------------

Crawling URL:   https://github.com/hashpwn
Base domain:    github.com
Crawl depth:    2
ngram len:      1-3
Crawl delay:    20ms (increase to avoid rate limiting)
Timeout:        10 sec
URL match:      hashpwn
Text match:     hashpwn
Scan/match:     22/21
Unique words:   847
Unique ngrams:  3816
Sorting wordlist by frequency...
Writing...      [====================] 100.00%
Output file:    hashpwn_spider.txt
RAM used:       0.003 GB
Runtime:        11.279s
```

### Page content filtering

When `-text-match` is used, Spider still crawls all discovered URLs. However, only pages containing the specified text are added to the wordlist.

Crawl progress displays the number of pages scanned and the number of pages matched:

```bash
spider -url 'https://en.wikipedia.org/wiki/PBKDF2' -crawl 2 -sort -text-match 'pbkdf2' -delay 10 -o pbkdf2_spider.txt
```

Example output:

```text
 ------------------
| Cyclone's Spider |
 ------------------

Crawling URL:   https://en.wikipedia.org/wiki/PBKDF2
Base domain:    en.wikipedia.org
Crawl depth:    2
ngram len:      1
Crawl delay:    10ms (increase to avoid rate limiting)
Timeout:        10 sec
Text match:     pbkdf2
Scan/match:     213/114
Unique words:   34539
Unique ngrams:  34539
Sorting wordlist by frequency...
Writing...      [====================] 100.00%
Output file:    pbkdf2_spider.txt
RAM used:       0.012 GB
Runtime:        13.715s
```

## Spider File Mode

File mode processes an existing local text file and generates a wordlist or n-grams.

### File mode example

```bash
spider -file kjv_bible.txt -sort -ngram 1-3
```

Example output:

```text
 ------------------
| Cyclone's Spider |
 ------------------

Reading file:   kjv_bible.txt
ngram len:      1-3
Processing...   [====================] 100.00%
Unique words:   35412
Unique ngrams:  877394
Sorting wordlist by frequency...
Writing...      [====================] 100.00%
Output file:    kjv_bible_spider.txt
RAM used:       0.073 GB
Runtime:        1.137s
```

## Usage Examples

### Create a wordlist from a website

If `-o` is not specified, the deduplicated wordlist is saved to a filename based on the target URL.

```bash
spider -url 'https://github.com/cyclone-github'
```

### Set the crawl depth and n-gram lengths

The following command uses a crawl depth of two and generates n-grams containing one through five words:

```bash
spider -url 'https://github.com/cyclone-github' -crawl 2 -ngram 1-5
```

### Set a custom output file

```bash
spider -url 'https://github.com/cyclone-github' -o wordlist.txt
```

### Set a delay between requests

Use `-delay` to specify the delay in milliseconds between requests and reduce the chance of being rate-limited:

```bash
spider -url 'https://github.com/cyclone-github' -delay 100
```

### Set the URL request timeout

Use `-timeout` to specify the request timeout in seconds. The default timeout is 10 seconds:

```bash
spider -url 'https://github.com/cyclone-github' -timeout 10
```

### Generate and frequency-sort n-grams

The following command generates n-grams containing one through three words and sorts the results by frequency:

```bash
spider -url 'https://github.com/cyclone-github' -ngram 1-3 -sort
```

### Filter crawled URLs

Use `-url-match` to only follow and crawl URLs containing the specified text:

```bash
spider -url 'https://github.com/cyclone-github' -url-match 'spider'
```

### Filter page content

Use `-text-match` to only add pages containing the specified text to the wordlist. All discovered URLs are still crawled:

```bash
spider -url 'https://en.wikipedia.org/wiki/PBKDF2' -text-match 'pbkdf2'
```

### Set a custom user-agent

```bash
spider -url 'https://github.com/cyclone-github' -agent 'foobar user agent'
```

### Process a local text file

The following command processes a local file, generates n-grams containing one through three words and sorts the results by frequency:

```bash
spider -file foobar.txt -ngram 1-3 -sort
```

Run `spider -help` to display all supported options.

## Supported Options

| Flag | Description |
|---|---|
| `-agent` | Custom HTTP user-agent |
| `-crawl` | Depth of links to crawl (default: `1`) |
| `-cyclone` | Display coded message |
| `-delay` | Delay in milliseconds between URL requests to avoid rate limiting (default: `10`) |
| `-file` | Path to a local file to process |
| `-ngram` | N-gram lengths, such as `1-3` for one, two and three-word n-grams (default: `1`) |
| `-o` | Output file for the generated wordlist or n-grams |
| `-sort` | Sort the output by frequency |
| `-text-match` | Only process pages containing the specified text; all URLs are still crawled |
| `-timeout` | URL request timeout in seconds (default: `10`) |
| `-url` | URL of the website to crawl |
| `-url-match` | Only crawl URLs containing the specified text |
| `-version` | Display version information |

## Help Output

```text
Usage of spider:
  -agent string
        Custom user-agent (default "Mozilla/5.0 (X11) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/148.0.0.0 Safari/537.36 Spider/1.0.0")
  -crawl int
        Depth of links to crawl (default 1)
  -cyclone
        Display coded message
  -delay int
        Delay in ms between each URL lookup to avoid rate limiting (default 10)
  -file string
        Path to a local file to scrape
  -ngram string
        Lengths of n-grams (e.g., "1-3" for 1, 2, and 3-length n-grams). (default "1")
  -o string
        Output file for the n-grams
  -sort
        Sort output by frequency
  -text-match string
        Only process pages with text containing this keyword (case-insensitive); all URLs are still crawled
  -timeout int
        Timeout for URL crawling in seconds (default 10)
  -url string
        URL of the website to scrape
  -url-match string
        Only crawl URLs containing this keyword (case-insensitive)
  -version
        Display version
```

## Compile from Source

Requirements:

- Git
- Go (see [go.mod](go.mod) for the current minimum Go version)

Clone the repository and compile Spider:

```bash
git clone https://github.com/cyclone-github/spider.git
cd spider
go build -trimpath -ldflags="-s -w" -o spider .
```

To compile and install Spider to `$GOBIN` or `$GOPATH/bin`:

```bash
go install -trimpath -ldflags="-s -w" .
```

Compile from source code how-to:

- https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

## Changelog

- https://github.com/cyclone-github/spider/blob/main/CHANGELOG.md

## Related Projects

- [hashgen](https://github.com/cyclone-github/hashgen) - High-performance hash generator written in Go
- [pcfg-go](https://github.com/cyclone-github/pcfg-go) - PCFG password generator and trainer written in pure Go
- [wordlist](https://github.com/cyclone-github/wordlist) - Collection of password recovery wordlists

## Mentions

- Go Package Documentation: https://pkg.go.dev/github.com/cyclone-github/spider
- Softpedia: https://www.softpedia.com/get/Internet/Other-Internet-Related/Cyclone-s-URL-Spider.shtml

## Antivirus False Positives

Several antivirus programs on VirusTotal incorrectly detect compiled Go binaries as malicious. This primarily affects Windows executable files, but is not limited to Windows.

If this concerns you, carefully review the source code and compile the binary yourself using the instructions above.

Uploading your locally compiled binaries to https://virustotal.com and leaving an up-vote or comment would also be helpful.

## License

See [LICENSE](LICENSE) for licensing information.

If you found Spider helpful, please consider giving this repository a star!
