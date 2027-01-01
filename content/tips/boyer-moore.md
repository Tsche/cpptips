---
title: 'Beating naive search with Boyer-Moore searchers'
description: 'Efficiently searching for needles in a very large haystack'
pubDate: 2027-01-01
tags: [C++]
categories: [C++]
toc: false
authors:
  - name: Matthew Taylor
    url: https://sub.fail
---

Consider looking for a subrange of a range. Since C++98 the standard library has provided a general answer in `std::search`:

```cpp
std::search(haystack.begin(), haystack.end(), needle.begin(), needle.end());
```

But consider what a naive implementation of this must do. At each iteration, it must run down the needle and break if a mismatch is found. This gives us a complexity of O(n x m); and for large strings that can add up. Fortunately, C++17 added a series of searchers to minimise that cost.

<!-- more -->

`std::boyer_moore_searcher` and `std::boyer_moore_horspool_searcher` were added to C++ as part of [N3905](https://wg21.link/n3905) and implement the [Boyer-Moore string-search algorithm](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_string-search_algorithm). The Horspool variant uses simpler tables, trading some skipping ability for less memory. These are built with a view of the needle, and are passed into `std::search` directly:

```cpp
auto searcher = std::boyer_moore_searcher{needle.begin(), needle.end()};
auto result = std::search(haystack.begin(), haystack.end(), searcher);
```

Searchers can also be reused, amortising the cost of construction:

```cpp
auto const searcher = std::boyer_moore_searcher{needle.begin(), needle.end()};

// Find the first instance in each chapter
std::vector<std::string_view> chapters = split_chapters(book);
std::vector<std::string_view::const_iterator> locations(chapters.size());

std::transform(chapters.begin(), chapters.end(), locations.begin(),
  [&](std::string_view chapter) {
    return std::search(chapter.begin(), chapter.end(), searcher);
  });
```

And they can also be passed a binary predicate to replace the predicate-based overloads of `std::search`:

```cpp
auto lower = [](unsigned char c) { return static_cast<char>(std::tolower(c)); };

// Case-insensitive search
auto ci_searcher = std::boyer_moore_searcher{
  needle.begin(), needle.end(),
  [=](char c) { return std::hash<char>{}(lower(c)); },
  [=](char lhs, char rhs) { return lower(lhs) == lower(rhs); }};
```

C++17 also includes a `std::default_searcher` which just delegates to the original C++98 implementation. This means that the original `std::search` algorithm can have the same interface as the searchers, so generic code can accept any searcher and you can swap between them when profiling.

The theoretical worst-case complexity is still O(n x m) for all searchers, but the ability to skip ahead on mismatches offered by Boyer-Moore can mean real complexity approaches O(n / m) for favourable input. However, the cost of better searching is additional semantic requirements on your ranges:

- The searchers hold a _view_ of the needle, and that view will dangle if the needle is destroyed.
- Both the needle and the haystack require random access iterators, rather than the forward iterators required by a plain `std::search`.
- The value type of the range must be hashable and equality comparable.
- The construction of the searcher allocates its tables, and this can throw.

Like all optimisations, you should profile your code before and after to determine whether these searchers improve your performance. The upfront cost of creating the searcher's internal tables can frequently outweigh any gains over the naive approach. The typical use-case where these searchers will come out on top is searching for long needles in very large haystacks: for small needles and small strings, `std::string::find` will frequently win out; and for needles in the order of tens of bytes, a modern SIMD-based search is hard to beat.
