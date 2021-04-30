基于 Android MediaExtractor 和 MediaMuxer 的视频裁剪合成工具，暂不支持H265编码格式的视频

使用方式如下

      step 1:

        allprojects {
		  repositories {
			  ...
			  maven { url 'https://jitpack.io' }
		  }
	  }


      step 2:

      	dependencies {
	        implementation 'com.github.amusiaHzr:VideoTools:version_1.0'
	  }


权限：

        <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
        <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>

合成：

      public void merge(View view) {
            // 输入文件
            File firstFile = new File(Environment.getExternalStorageDirectory(), "input1.mp4");
            File secondFile = new File(Environment.getExternalStorageDirectory(), "input2.mp4");
            File thirdFile = new File(Environment.getExternalStorageDirectory(), "input.mp4");
            //输出文件
            File outputFile = new File(Environment.getExternalStorageDirectory(), "output.mp4");
            //第一个参数是输出文件地址
            //后面可输入多个视频合成
            //合成完毕后回调
            videoMixer.setPath(outputFile.getAbsolutePath(),
                    firstFile.getAbsolutePath(),
                    secondFile.getAbsolutePath(),
                    thirdFile.getAbsolutePath())
                    .setCallback(new VideoCallback() {
                        @Override
                        public void onSuccessful(String path) {
                            Log.d(TAG, "onSuccessful: " + path);
                        }

                        @Override
                        public void onFailed(Exception e) {
                            Log.d(TAG, "onFailed: " + e.getMessage());
                        }
                    })
                    .start();
        }


裁剪：

      public void split(View view) {
            // 需要被裁剪的文件
            File input = new File(Environment.getExternalStorageDirectory(), "output.mp4");
            // 裁剪后的文件
            File output = new File(Environment.getExternalStorageDirectory(), "clip.mp4");
            // 两个文件地址，裁剪的起始时间，单位秒
            videoClipper.setPathAndDuration(input.getAbsolutePath(), output.getAbsolutePath(), 10, 30)
                    .setCallback(new VideoCallback() {
                        @Override
                        public void onSuccessful(String path) {
                            Log.d(TAG, "onSuccessful: " + path);
                         }

                        @Override
                        public void onFailed(Exception e) {
                            Log.d(TAG, "onFailed: " + e.getMessage());
                        }
                     }).start();
         }

