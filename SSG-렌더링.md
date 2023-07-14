## SSG 렌더링
- 원하는 슬러그에 한해서 페이지를 미리 생성.

```ts
// /app/posts/[slug]/page.tsx
 
// featured된 페이지만 미리 생성.
export async function generateStaticParams() {
  const posts = await getFeaturedPosts();
  return posts.map((post) => ({
    slug: post.path,
  }));
}
```
```bash
$ npm run build
```


![image](https://github.com/MinJeung-Kim/Roxie-Blog/assets/79193369/a39c42d8-2785-4632-93c5-7f369fb1061b)
