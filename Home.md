
# 试卷缓存
`com.huijia.eap.quiz.cache.QuizCache`

使用方法
`QuizCache.me().getQuiz(quizId)`

更新、删除试卷后需要刷新缓存
`
QuizCache.me().update(Quiz quiz)
QuizCache.me().delete(long quizId)
`