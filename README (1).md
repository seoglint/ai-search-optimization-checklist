# AI Search Optimization Checklist

A practical technical checklist for preparing websites for AI-powered search experiences such as ChatGPT, Google AI Overviews, and Perplexity.

Maintained by [SEOGlint](https://www.seoglint.com/).

## Overview

AI search optimization builds on traditional SEO practices. It focuses on making website content accessible, useful, technically sound, and understandable.

This repository provides a practical starting point for developers, website owners, and SEO professionals.

## Seven-Point AI Search Readiness Checklist

### 1. AI Crawler Accessibility

- [ ] Review robots.txt configuration.
- [ ] Understand different crawler purposes.
- [ ] Check server-level access restrictions.
- [ ] Verify important pages are accessible.

Useful resource: [Google robots.txt documentation](https://developers.google.com/search/docs/crawling-indexing/robots/intro)

### 2. Answer-First Content

- [ ] Use descriptive H1 and H2 headings.
- [ ] Answer important questions directly.
- [ ] Include practical examples.
- [ ] Support claims with reliable sources.
- [ ] Avoid unnecessary repetition.

### 3. Structured Data

- [ ] Implement relevant Schema.org markup.
- [ ] Use valid JSON-LD.
- [ ] Match structured data with visible content.
- [ ] Validate markup before deployment.

Useful resource: [Google Search structured data documentation](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)

### 4. Technical SEO

- [ ] Check HTTP response codes.
- [ ] Review canonical URLs.
- [ ] Check robots meta directives.
- [ ] Submit an XML sitemap.
- [ ] Audit internal links.
- [ ] Review mobile usability.
- [ ] Check JavaScript rendering.

### 5. Brand Consistency

- [ ] Maintain accurate organization information.
- [ ] Keep author profiles consistent.
- [ ] Verify official website links.
- [ ] Publish clear product and service descriptions.

### 6. Relevant Backlinks

- [ ] Publish useful original resources.
- [ ] Create technical tutorials.
- [ ] Develop free tools and documentation.
- [ ] Earn relevant editorial references.
- [ ] Avoid artificial link schemes.

### 7. AI Search Visibility Measurement

- [ ] Monitor Google Search Console.
- [ ] Review organic clicks and impressions.
- [ ] Track referral traffic.
- [ ] Monitor relevant brand mentions.
- [ ] Run repeatable AI search prompt tests.

## Useful Diagnostic Commands

Check HTTP headers:

```bash
curl -IL https://example.com/
```

Inspect robots.txt:

```bash
curl -s https://example.com/robots.txt
```

Retrieve the homepage HTML:

```bash
curl -Ls https://example.com/
```

Replace `example.com` with your own website.

## Further Reading

Complete guide:
[AI Search Optimization: 7 Best Practices to Get Your Website Discovered by ChatGPT, Google AI Overviews & Perplexity](https://www.seoglint.com/blog/ai-search-optimization-guide.html)

Free website checker:
[SEOGlint](https://www.seoglint.com/)

## Important Note

This checklist is an educational website-readiness resource. Completing it does not guarantee Google rankings, AI citations, or inclusion in AI-generated answers.

## About SEOGlint

SEOGlint provides free website SEO and AI search readiness checking tools to help website owners identify optimization opportunities.

- Website: https://www.seoglint.com/
- GitHub: https://github.com/seoglint

## Contributing

Suggestions and improvements that make this checklist more useful to website developers are welcome.
