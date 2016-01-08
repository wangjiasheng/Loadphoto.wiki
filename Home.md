### 1、MVN仓库地址
maven 
{
     url 'https://dl.bintray.com/314232332/maven'
}
### 2、引用方式
compile 'com.wjs.library:loadphoto:0.1@aar'
### 3、加载本地图片         
        ImageView iv= (ImageView) findViewById(R.id.mImageView);
        ImageUtils urls=new ImageUtils(this);
        urls.setAliveTime(1000 * 60 * 60);//文件缓存声明周期
        urls.setCacheDir("android/项目名/cache");  //缓存文件夹
        urls.setLoadfaileResourse(R.mipmap.ic_launcher);//加载失败图片
        urls.setLoadingResourse(R.mipmap.ic_launcher);//加载中图片
        urls.setSize(105, 68);//加载图片尺寸
        urls.setThreadPoolSize(5);//设置同时加载图片的数量
        String path="file://"+ Environment.getExternalStorageDirectory().getAbsolutePath()+ File.separator+"zhenmian.png";
        urls.loadImage(iv, path);