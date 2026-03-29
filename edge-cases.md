# Edge Case Test Document

This document is designed to test Gitnotate edge cases.

## Section 1: Special Characters

This paragraph contains quotes and special chars: she said "hello world" and used <html> tags, & ampersands, {braces}, [brackets], and (parentheses).

## Section 2: Short Text

A B C D E F G H I J K L M N O P Q R S T U V W X Y Z

## Section 3: Very Long Paragraph

The quick brown fox jumps over the lazy dog. This sentence is being repeated to create a very long paragraph that exceeds 100 characters for testing purposes. The quick brown fox jumps over the lazy dog again and again. We need to ensure that selecting an entire paragraph with more than 100 characters works correctly with the metadata injection system. This paragraph continues with additional text to make it even longer, including references to microservices architecture, distributed systems, cloud-native applications, containerization with Docker and Kubernetes, and CI/CD pipelines. The total character count should be well over 500 characters.

## Section 4: Single Characters

x

## Section 5: Unicode and Emoji

Revenue grew by 23.5% with emoji celebrations and accented characters like cafe and naive plus symbols like copyright, trademark, euro, and yen.

## Section 6: Code-like Content

The function calculateRevenue(q3Data, projections) returns a Promise that resolves with computed financial metrics. Use const result = await calculateRevenue(data, opts); to invoke it.

## Section 7: Nested Formatting

**Bold text with inline code inside** and *italic with code too*. Also ~~strikethrough~~ and links and footnotes.

## Section 8: Whitespace Edge Cases

This line has leading spaces.
This    line    has    multiple    internal    spaces.

## Section 9: Numbers and Data

Revenue: 4200000.00 | Growth: +23.5% | Users: 1234567 | Uptime: 99.99% | Latency: 45ms p99
