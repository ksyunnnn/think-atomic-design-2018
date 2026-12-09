<template>
  <div>
    <section class="questions-wrapper">
      <div
        v-if="loaded"
        class="questions scroll_list">
        <div class="question scroll_item" v-bind:key="question.id" v-if="question['AtomicDesign実践に関しての悩み']" v-for="question in questions">
          <div class="label">
            AtomicDesign実践に関しての悩み
          </div>
          <div class="content">
            <span>{{question["AtomicDesign実践に関しての悩み"]}}</span>
          </div>
          <div class="role">
            {{question["職種"]}}
          </div>
        </div>
      </div>
      <div class="loading" v-if="!loaded">loading</div>
    </section>

    <section class="questions-wrapper">
      <div
        v-if="loaded"
        class="questions scroll_list">
        <div class="question scroll_item" v-bind:key="question.id" v-if="question['AtomicDesignに関して知りたいこと']" v-for="question in questions">
          <div class="label">
            AtomicDesignに関して知りたいこと
          </div>
          <div class="content">
            <span>{{question["AtomicDesignに関して知りたいこと"]}}</span>
          </div>
          <div class="role">
            {{question["職種"]}}
          </div>
        </div>
      </div>
      <div class="loading" v-if="!loaded">loading</div>
    </section>

    <section class="questions-wrapper">
      <div
        v-if="loaded"
        class="questions scroll_list">
        <div class="question scroll_item" v-bind:key="question.id" v-if="question['AtomicDesignのダメなところ']" v-for="question in questions">
          <div class="label">
            AtomicDesignのダメなところ
          </div>
          <div class="content">
            <span>{{question["AtomicDesignのダメなところ"]}}</span>
          </div>
          <div class="role">
            {{question["職種"]}}
          </div>
        </div>
      </div>
      <div class="loading" v-if="!loaded">loading</div>
    </section>

    <section class="questions-wrapper">
      <div
        v-if="loaded"
        class="questions scroll_list">
        <div class="question scroll_item" v-bind:key="question.id" v-if="question['その他なにか質問']" v-for="question in questions">
          <div class="label">
            その他なにか質問
          </div>
          <div class="content">
            <span>{{question["その他なにか質問"]}}</span>
          </div>
          <div class="role">
            {{question["職種"]}}
          </div>
        </div>
      </div>
      <div class="loading" v-if="!loaded">loading</div>
    </section>

  </div>
</template>

<script>
export default {
  data () {
      return {
        loaded: false,
        questions: []
      }
    },
  mounted () {
    fetch(
      'https://script.google.com/macros/s/AKfycbx2rkfiMpCWmrJxxwO4Rjw2ouh4NDNGaYZjiUVKQTZ2Q2hMeGc/exec',
    )
      .then(res => res.json())
      .then(
      result => {
        this.questions = result
        this.loaded = true
      }
    )
  }
}
</script>

<style lang="scss" scoped>
@import './../../../../assets/variable';
.questions-wrapper {
  background: $blue;
  min-height: 80vh;
  display: flex;
  align-items: center;
  margin-bottom: 120px;
}
.questions {
  padding: 0 24px;
  // max-width: 1024px;
  margin: auto;
  .question {
    width: 290px;
    height: 360px;
    background: $white;
    white-space: normal;
  }
  .label {
    font-weight: bold;
    background: $blueDark;
    padding: 8px;
    height: 40px;
  }
  .content {
    display: flex;
    align-items: center;
    height: 280px;
    padding: 0 16px;
    font-size: 14px;
  }
  .role {
    display: inline-block;
    margin: 0 16px;
    padding: 2px 4px;
    font-size: 11px;
    background: $blue;
    float: right;
  }
}
.loading {
  width: 100%;
  text-align: center;
}
.scroll_list {
  overflow-x: auto;
  overflow-y: hidden;
  white-space: nowrap;
  -webkit-overflow-scrolling: touch;

  padding: 1em 0;
  &::-webkit-scrollbar {
    display: none;
  }
}
.scroll_item {
  display: inline-block;
  margin-right: 12px;
  &:first-child {
    margin-left: 12px;
  }
}
</style>



// WEBPACK FOOTER //
// src/components/atomic/organisms/Questions/index.vue