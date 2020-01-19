原因是占位图尺寸比控件尺寸小，没有撑满导致
必须设置setDefaultRequestOptions方法
不能通过设置apply解决，参考：https://apkdv.com/glide-loading-imageview-display-incomplete-problem.html

        RequestOptions defaultOptions = new RequestOptions()
                .diskCacheStrategy(DiskCacheStrategy.ALL)
                .centerCrop()
                .placeholder(placeholder)
                .error(error)
                .fitCenter();

        Glide.with(context)
                .setDefaultRequestOptions(defaultOptions)
                .asBitmap()
                .load(rectImageUrl)      //设置图片路径
//                .apply(options)
                .into(view);