retrieverが返すのはListである。これをcontextに入れると・・・

```
retriever = vectordb.as_retriever( 
  search_type="similarity", 
  search_kwargs={"k": 3} )

chain = ( 
  {"context": retriever, 
   "input": RunnablePassthrough()
  } 
  | prompt | llm | output_parser )
```

Chat-GPT の指摘：
> プロンプト内で Documentオブジェクトの repr っぽい文字列に変換されがちで、
> LLMにとって読みづらい／ノイズが多いです。
> つまり危険なのは「動かない」ではなく、回答品質が不安定になることです。
> 
> 追加するのは「Documentの中身をテキストに整形する関数」だけです。

というわけでこのように修正。

```
from langchain_core.runnables import RunnableLambda, RunnablePassthrough

def format_docs(docs):
    return "\n\n".join(d.page_content for d in docs)

chain = (
    {
        "context": retriever | RunnableLambda(format_docs),
        "input": RunnablePassthrough(),
    }
    | prompt | llm | output_parser
)
```
