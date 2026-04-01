# Edge Case Test Document

This document is designed to test Gitnotate edge cases across various text patterns and formatting scenarios.

## Section 1: Special Characters

This paragraph contains quotes and special chars: she said "hello world" and used <html> tags, & ampersands, {braces}, [brackets], and (parentheses). Additional special chars: `backticks`, $dollar, %percent, ^caret, ~tilde, |pipe|, and backslash\.

## Section 2: Short Text

A B C D E F G H I J K L M N O P Q R S T U V W X Y Z a b c d e f g h i j k l m n o p q r s t u v w x y z

## Section 3: Very Long Paragraph

The quick brown fox jumps over the lazy dog. This sentence is being repeated to create a very long paragraph that exceeds 100 characters for testing purposes. The quick brown fox jumps over the lazy dog again and again. We need to ensure that selecting an entire paragraph with more than 100 characters works correctly with the metadata injection system. This paragraph continues with additional text to make it even longer, including references to microservices architecture, distributed systems, cloud-native applications, containerization with Docker and Kubernetes, and CI/CD pipelines. The total character count should be well over 500 characters. Furthermore, we add even more text about machine learning model deployment, A/B testing frameworks, feature flag management systems, and real-time analytics dashboards powered by Apache Kafka and ClickHouse.

## Section 4: Single Characters

x y z

## Section 5: Unicode and Emoji

Revenue grew by 23.5% with emoji celebrations and accented characters like cafe, naive, resume, and uber plus symbols like copyright, trademark, euro, pound, yen, and mathematical operators.

## Section 6: Code-like Content

The function calculateRevenue(q3Data, projections) returns a Promise that resolves with computed financial metrics. Use const result = await calculateRevenue(data, opts); to invoke it. Error handling: try { await process(); } catch (err) { logger.error(err); }

## Section 7: Nested Formatting

**Bold text with inline code inside** and *italic with code too*. Also ~~strikethrough text here~~ and links and image references and footnotes. ***Bold italic combined*** with __underline-style bold__.

## Section 8: Whitespace Edge Cases

   This line has leading spaces preserved.
This    line    has    multiple    internal    spaces    throughout.
Trailing spaces follow here.   

## Section 9: Numbers and Data

Revenue: 4200000.00 | Growth: +23.5% | Users: 1234567 | Uptime: 99.99% | Latency: 45ms p99 | Error rate: 0.01% | Cache hit ratio: 97.3%

## Section 10: Multi-line Adjacent Content

Line one of adjacent content for testing cross-line selection behavior.
Line two continues immediately after line one without any blank lines.
Line three is the final adjacent line in this group of test content.