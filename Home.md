Welcome to the Wiki wiki!
测试Wiki页面1

![](http://img01.sogoucdn.com/app/a/100520093/e18d20c94006dfe0-2857e2f09ca9e0a0-21ad36e6d149519bff11dc6a17f21715.jpg)

1. [home](https://github.com/itgoyo/Wiki/wiki/Home/)
2. [demo1](https://github.com/itgoyo/Wiki/wiki/Demo1/)

```
//进入课堂
    class EnterEClassListener implements View.OnClickListener {
        private int position;
        private String dateBookId;

        public EnterEClassListener(int position, String dateBookId) {
            this.position = position;
            this.dateBookId = dateBookId;
        }

        @Override
        public void onClick(View v) {
            // TODO Auto-generated method stub
            //Toast.makeText(mContext, "进入课堂", Toast.LENGTH_SHORT).show();
            Intent intent = new Intent();
            intent.setAction("android.intent.action.VIEW");
            Uri content_url = Uri.parse(getUrl(dateBookId));
            intent.setData(content_url);
            mContext.startActivity(intent);
        }
    }
```

* 1
* 2
* 3

1. 1

> 啦啦啦啦德玛西亚


***


不是吧